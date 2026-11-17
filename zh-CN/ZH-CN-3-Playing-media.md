# 3. 播放媒体
> [!NOTE]
> 可配置项：`player.defaultQuality`、`player.cacheBudget`、`player.watertx.cache` 和
> `player.watertx.texturesBudget`。请查看 `config/watermedia.toml` 中它们的注释。

## 3.1 创建与控制播放器
```java
MediaPlayer player = PlayerAPI.player(mrl, 0,
        () -> PlayerAPI.glEngine(renderThread, renderExecutor),
        PlayerAPI::jsEngine);
if (player == null) {
    throw new IllegalStateException("Source is unavailable or its backend failed");
}
try {
    if (!player.start()) throw new IllegalStateException("Player refused to start");
} catch (RuntimeException | Error failure) {
    player.release();
    throw failure;
}
```

当媒体源仍在解析中、索引不存在、缺少后端或构造时抛出 `Exception` 时，`player` 返回 null（`Error`
则会继续向上抛出）。重试之前，先检查 MRL 的状态。这里会再次检查黑白名单，此时被拒绝的链接会让其 MRL 变为 `BLOCKED`。

- supplier 只在需要时运行，图片永远不会调用音频 supplier。
- supplier 返回 null 时会省略对应的输出，例如在纯音频播放时用 `() -> null` 作为图形引擎。
- 绝不要在多个播放器之间共享引擎。

`TxMediaPlayer` 播放支持的图片和动画，`FFMediaPlayer` 通过 _FFmpeg_ 播放音频和视频，`ServerMediaPlayer`
则是一个同步时钟，不做解码，也没有原生引擎。

这三种播放器共用同一套控制方法：调用生效时返回 `true`，被拒绝时返回
`false`（当前无法执行、已经释放，或者速度超出范围）。输出设置方法没有返回值。

```java
// PLAY, PAUSE AND STOP
boolean started = player.start();                 // PLAYS FROM THE BEGINNING; ALSO RESTARTS AN ENDED, STOPPED OR FAILED PLAYER
boolean startedPaused = player.startPaused();     // THE SAME, BUT LANDS PAUSED (SAFER THAN start() FOLLOWED BY pause())
boolean paused = player.pause();                  // false WHEN ALREADY PAUSED, ENDED, STOPPED OR FAILED; WHILE LOADING IT WAITS FOR THE PIPELINE
boolean resumed = player.resume();                // false UNLESS PAUSED
boolean pauseChanged = player.pause(wantPaused);  // pause() OR resume() FROM A FLAG, SUCH AS A CHECKBOX
boolean toggled = player.togglePlay();            // PAUSES, RESUMES, OR STARTS AN ENDED OR STOPPED PLAYER AGAIN
boolean stopped = player.stop();                  // STOPPED WITH time() AT 0; false WHEN ALREADY STOPPED OR NEVER STARTED

// MOVE THROUGH THE MEDIA (MILLISECONDS, CLAMPED TO THE DURATION)
boolean sought = player.seek(15_000);             // PRECISE; ON AN ENDED OR STOPPED PLAYER IT RESTARTS PAUSED AT THE TARGET
boolean soughtQuick = player.seekQuick(15_000);   // FASTER, LESS PRECISE ON VIDEO; THE SAME AS seek() ON IMAGES
boolean skipped = player.skipTime(-10_000);       // RELATIVE TO time(); NEGATIVE GOES BACK
boolean forwarded = player.forward();             // 5 SECONDS AHEAD (1 SECOND ON ANIMATIONS)
boolean rewound = player.rewind();                // 5 SECONDS BACK (1 SECOND ON ANIMATIONS)
boolean stepped = player.nextFrame();             // ONLY WHILE PAUSED AND NOT FOLLOWING A CLOCK
boolean steppedBack = player.previousFrame();     // ONLY WHILE PAUSED AND NOT FOLLOWING A CLOCK

// PLAYBACK OPTIONS
boolean speedChanged = player.speed(1.25f);       // (0, 4]; false ON LIVE STREAMS, JAVA SOUND OR A RATE THE AUDIO ENGINE REFUSES
boolean repeatChanged = player.repeat(true);      // false ONLY AFTER release()
boolean trackChanged = player.audioTrack(track);  // SEE AUDIO TRACKS AND LANGUAGES
boolean placed = player.spatialAudio(position);   // SEE SPATIAL AUDIO; false WITHOUT A SPATIAL OPENAL ENGINE

// OUTPUT SETTINGS: ALWAYS TAKEN, SO THEY RETURN NOTHING
player.volume(50);                                // 0 TO 100, CLAMPED; MUTE NEVER CHANGES IT
player.mute(true);
player.quality(MediaQuality.HIGH);                // THE CLOSEST AVAILABLE; HOT SWITCH ON VIDEO, NEXT START ON IMAGES
player.scale(1280, 720);                          // UPLOAD SIZE CAP PER AXIS, 0 FOR NO CAP
player.lod(MediaPlayer.LodLevel.FAR);             // UPLOAD SIZE BY DISTANCE: MAX 100%, CLOSE 75%, NEAR 50%, FAR 25%, FAR_AWAY 10%
player.displayTime(10_000);                       // A STILL IMAGE ENDS AFTER THIS AND NEVER LOOPS; 0 KEEPS IT UNTIL STOPPED
player.audioLanguage("es-MX");                    // PREFERRED AUDIO LANGUAGE FROM THE NEXT START

// WHAT THE MEDIA ALLOWS: ASK BEFORE SHOWING A CONTROL
boolean playable = player.canPlay();              // FROM THE FIRST SUCCESSFUL LOAD (FROM CREATION ON A CLOCK) UNTIL IT FAILS OR IS RELEASED
boolean seekable = player.canSeek();              // false UNTIL THE SOURCE OPENS, ON LIVE STREAMS AND ON STILL IMAGES
boolean speedable = player.canSpeed();            // A PURE QUERY, SAFE FROM ANY THREAD ON EVERY FRAME
boolean live = player.live();                     // false UNTIL THE SOURCE OPENS
boolean positional = player.spatial();            // POSITIONAL AUDIO IS AVAILABLE

// WHERE IT IS
MediaPlayer.Status status = player.status();      // ALSO playing(), paused(), buffering(), ended(), error()...
long time = player.time();                        // 0 BEFORE THE FIRST FRAME, THE DURATION ONCE ENDED
long duration = player.duration();                // 0 WHEN UNKNOWN OR LIVE
int buffered = player.buffered();                 // 0 TO 100: REAL PROGRESS WHILE A VIDEO LOADS OR BUFFERS; IMAGES AND CLOCKS REPORT 100 OR 0
float fps = player.fps();                         // 0 UNTIL KNOWN
Throwable failure = player.exception();           // WHY IT LANDED IN ERROR
int width = player.width();                       // UPLOADED SIZE; sourceWidth() AND sourceHeight() GIVE THE NATIVE ONE
int height = player.height();

// DRAW: ON THE RENDER THREAD, READ FRESH ON EVERY FRAME
long texture = player.texture();                  // OPENGL TEXTURE NAME OR VULKAN VkImageView HANDLE; 0 MEANS NOTHING TO DRAW

// CLEAN UP WHEN THE HOST DROPS THE SURFACE, FAILED PLAYBACK INCLUDED
player.release();                                 // IDEMPOTENT, LEAVES status() AT STOPPED; NEVER FROM A LISTENER OR PLAYBACK THREAD
```

请在音频上下文为当前上下文时调用 `speed(...)`：时钟只会采用音频引擎接受了的速率。内置图形引擎暂时还不接受压缩的 BC
纹理。

```java
final MediaPlayer.StatusListener playlist = new MediaPlayer.StatusListener() {
    @Override
    public void onStatus(final MediaPlayer source, final MediaPlayer.Status previous, final MediaPlayer.Status current) {
        // EVERY REAL TRANSITION, ONE AT A TIME AND IN ORDER; KEEP IT SHORT AND NEVER BLOCK
        if (current != MediaPlayer.Status.ENDED) return;
        source.onStatus(this); // ENDED, STOPPED AND ERROR CONSUME THE LISTENERS: REGISTER AGAIN TO KEEP HEARING
        source.start();        // RESTARTING HERE IS FINE; source.release() NEVER IS
    }
};
player.onStatus(playlist); // ADDING IT TWICE KEEPS IT ONCE
```

- 监听器运行在驱动这次变化的线程上：播放线程、同步计时器（ticker），或者在图片上，调用 `status()`、`time()` 或
  `texture()` 的线程。
- 持有播放器的锁时，或者在 `release()` 正在等待的线程上，监听器绝不会运行。`release()` 发出的 `STOPPED`
  会在一切（包括引擎）都释放之后才到达。

| 播放器状态 | 含义 |
| --- | --- |
| `WAITING` | 已创建，正在等待启动条件。 |
| `LOADING` | 正在加载或准备媒体。 |
| `BUFFERING` | 正在等待足够的数据以继续播放。 |
| `PLAYING` | 正在播放媒体。 |
| `PAUSED` | 已暂停，可随时恢复。 |
| `STOPPED` | 已停止，可从头开始播放。 |
| `ENDED` | 已播放到媒体末尾。 |
| `ERROR` | 播放遇到了故障。 |

`Status.allows(next)` 用来判断暂停、恢复、缓冲、结束、停止或失败能否直接转到
`next`。启动、跳转和重新启动遵循各自的规则：`LOADING` 在管线打开时（或者停止、失败时）结束，在 `ENDED` 或 `STOPPED`
上跳转会重新启动，而 `STOPPED` 没有任何直接转换。

## 3.2 音轨与语言
配音视频以及带有多个音频流的文件会播放原始音频（或文件的默认音频），除非你另行指定。

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- 选择顺序是：你用 `audioTrack(...)` 选的音轨，然后是
  `audioLanguage(...)`，然后是原始音轨（或文件的默认流），否则就是第一个。`es-MX` 会先选 `es-MX`，然后是 `es-419`、`es`
  或 `spa`。没有 `audioLanguage(...)` 时播放的是原始音频，绝不会自动选用配音。
- `audioTracks()` 为每个流列出一个
  `AudioTrack(track, stream, name, lang)`：先是主文件的流，然后是每个独立音轨的流。`track` 是 `AudioTrack.MAIN`
  或独立音轨的索引，`stream` 是其中的 _FFmpeg_ 索引。
- 尚未播放过的独立音轨会显示为一个 `provisional()` 条目（`stream` 为 -1），带有平台提供的名称和语言，
  所以列出音轨时不会打开每一条配音。一旦播放过，它的真实音频流就会取而代之。这个列表不可变，任何线程都可以读取。
- 选择发生变化时，`audioTrack(track)` 返回 `true`。
  正在运行的播放器会在当前时间重建它的管线（直播流会跳到直播的最新位置），而且这个选择在切换画质和重新启动后依然保留。
  `audioTrack()` 返回当前正在播放的音轨。图片播放器、服务器播放器以及没有音频的播放器不会列出任何内容。

## 3.3 选择引擎
Vulkan 优先，OpenGL 继续受支持。使用哪个后端由你的渲染层决定。

| 工厂方法 | 宿主的责任 |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | 执行器运行在 OpenGL 上下文的线程上：每帧都要运行它的任务，`release()` 之后也要再运行一次。两个参数都为 null 时，调用线程必须持有该上下文。绝不要把引擎移到另一个上下文。 |
| `PlayerAPI.vkEngine(context)` | 传入一个生命周期比引擎更长的 `VKContext`：你的提交和呈现要用 `queueLock()` 包住，并在你正在处理中的帧完成后运行 `retire(...)` 回调（设备销毁时要全部运行）。要在 GPU 上解码，请参见 [Vulkan 解码](#vulkan-解码)。 |
| `PlayerAPI.awtEngine(onFrame)` | 在 AWT/Swing 界面中绘制发布出来的图像；按需把可选回调切换到 UI 线程上执行。 |
| `PlayerAPI.jfxEngine(onFrame)` | 需要 JavaFX 13+ 运行时；把引擎的图像绑定到你的界面上。没有该运行时，工厂方法会抛出 `IllegalStateException`，而不是链接错误。 |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | 无需图形上下文即可捕获帧，适合测试和图像处理。和所有引擎一样，它只存在于客户端；专用服务器只能创建 `ServerMediaPlayer` 时钟。 |
| `PlayerAPI.alEngine()` | OpenAL 上下文必须在音频线程上是当前上下文。 |
| `PlayerAPI.alEngine(true)` | 与上面相同的 OpenAL 约定，通过带位置的单声道输出端播放（立体声对和额外扬声器）。 |
| `PlayerAPI.jsEngine()` | 有可用的 Java Sound 设备和线路（line）；不支持定位音频。 |

> [!IMPORTANT]
> **OpenGL**：在 GPU 上转换 YUV 和灰度视频需要 OpenGL 3.2 core（GLSL 150）；不满足时，帧会在 CPU 上转换为
> BGRA。直接从解码线程上传需要 OpenGL 4.4 或 `ARB_buffer_storage`；较旧的驱动会在渲染线程上通过两个像素缓冲区上传。

> [!IMPORTANT]
> **Vulkan**：`queue()` 必须能接受计算和传输工作。
> - **零拷贝**：当设备启用 `VK_EXT_external_memory_host`（`hostImportSupported()` 返回 true）且平面缓冲区按
>   `minImportedHostPointerAlignment()` 对齐时，解码后的平面无需 CPU 拷贝即可到达 GPU；否则会通过暂存缓冲区拷贝。
> - **硬件 YUV 转换**：当设备启用 `samplerYcbcrConversion`（Vulkan 1.1，`ycbcrSampler()` 返回
>   true）时，尺寸为偶数且不使用 BT.2020 原色的 8 位 SDR NV12 以及 YUV 4:2:0、4:2:2 和 4:4:4
>   帧会在采样器硬件中转换；其他所有布局都使用计算通道（compute pass）。
> - **布局**：除了 8 位的 BGRA、RGBA、YUYV 和 UYVY
>   之外，其他布局需要它的平面格式支持采样、线性过滤和传输写入，否则会回退到 BGRA。RGB 总是会回退。
> - **GPU 解码**：见 [Vulkan 解码](#vulkan-解码)。

引擎是密封的：你提供的是上下文和执行器，而不是你自己的引擎。每个引擎自行管理它的纹理、音源和缓冲区。

每个引擎都遵循同一套生命周期：

- `release()` 是幂等的，绝不能与向它输送数据的播放器同时运行，调用后引擎就不再工作：`released()` 为 true，`texture()`
  返回 0。
- 播放器在上传前会检查 `supports(format, bits)`，引擎不接受某个布局时会回退到 8 位 BGRA。
- 上传永远不会抛出异常：驱动出错时会丢弃该帧并记录一条错误日志，屏幕上保留最后一帧。
- 软件引擎和无头引擎暴露的是一个非零的哨兵值，而不是 GPU 句柄，所以只需把句柄和 0 比较。
- `PixelFormat.planeWidth`、`planeHeight`、`texelBytes` 和 `frameBytes`
  计算引擎每个平面的尺寸，例如用来了解它占用多少内存。它们像 _FFmpeg_ 一样向上取整，所以奇数尺寸不会丢失色度。

色彩处理：

- OpenGL 和 Vulkan 引擎会按照每个视频声明的矩阵（BT.601、BT.709 或 BT.2020）、范围和色度位置来转换
  YUV。视频什么都没声明时，它们会像 _mpv_ 一样推测：SD 帧（宽度小于 1280 像素且高度不超过 576 行）用 BT.601，其他情况用
  BT.709。
- PQ 和 HLG HDR 会以 SDR 显示，BT.2020 色彩映射到 BT.709，高光经过压缩，使 1000 尼特的峰值亮度刚好达到白色。
- 同一个上下文或设备上的引擎共享这套转换，它会随最后一个引擎一起消失。在销毁上下文或设备之前，请释放每个引擎，
  并让它的清理工作执行完（在 OpenGL 执行器上或在 `VKContext.retire` 中）。
- 软件引擎拿到的是由 _FFmpeg_ 按声明的矩阵和范围转换出的 BGRA，不做 HDR 色调映射。

OpenAL 要求每个播放器线程（包括同步计时器）都把它的上下文设为当前上下文。Java Sound
不需要额外加锁；当音频块放不进线路时，它会打开一条更宽的线路，并丢弃旧线路中还留着的内容。

> [!IMPORTANT]
> **OpenAL**：在普通引擎上，4、6、7 和 8 声道音频需要
> `AL_EXT_MCFORMATS`（空间引擎会把一切都折叠为立体声）；单声道和立体声的 float 与 double 采样需要 `AL_EXT_FLOAT32` 和
> `AL_EXT_DOUBLE`（环绕声的 float 随 `AL_EXT_MCFORMATS` 提供）；而要让时钟计入设备的输出延迟，则需要
> `AL_SOFT_source_latency`。缺少这些扩展时，音频会转换为设备能播放的格式。使用 EFX 的[环境处理器](#环境处理器)需要
> `ALC_EXT_EFX`。

独立应用（直接打开 WATERMeDIA JAR）默认使用 Vulkan，除非你选择了 OpenGL；没有 Vulkan 时，它这一次会改用 OpenGL
启动，但不会改变你的选择。`-Dwatermedia.engine=opengl` 或 `-Dwatermedia.engine=vulkan`
可以为一次启动强制指定引擎。它的设置（引擎、界面缩放、CRT 效果和点击音效）保存在 `config/app.properties` 中。

### Vulkan 解码
默认情况下 `VKContext.deviceInfo()` 返回 null，视频从内存上传。重写它，告诉它你是如何创建设备的（传给 `vkCreateDevice`
的特性链，设备存活期间不能释放或改动它；已启用的实例扩展和设备扩展；以及每个队列族创建的队列），_FFmpeg_ 就会用 Vulkan
Video 解码 H.264、H.265 和 AV1，无需经过内存中转。

> [!IMPORTANT]
> Vulkan 解码需要：
> - 启用了 `timelineSemaphore` 和 `synchronization2` 的 Vulkan 1.3 实例和设备。
> - `VK_KHR_video_queue`、`VK_KHR_video_decode_queue`，以及每种需要加速的编码格式对应的解码扩展：
>   `VK_KHR_video_decode_h264`、`VK_KHR_video_decode_h265` 或 `VK_KHR_video_decode_av1`。
> - 你的设备上有空闲队列，或者具备用于孪生设备的外部内存和信号量扩展，两者都在下文说明。
> - 支持 Vulkan Video 的原生库（`CodecsAPI.vulkanDecode()` 返回 true），并开启 `codecs.ffmpeg.hardwareAccel`。

此时 _FFmpeg_ 会在以下两处之一解码：

- **你的设备**：当它有可以留给 _FFmpeg_ 的空闲队列时，也就是除 `queue()`
  之外的一个计算队列（它也承担传输工作）和一个视频解码队列，并且 `queue()` 是 `queueFamily()` 中最后创建的队列。_FFmpeg_
  会占用每个队列族中的其他所有队列，并从它的线程向这些队列提交，所以只要还有播放器存在，就不要碰这些队列，也不要调用
  `vkDeviceWaitIdle`；请等待你自己的队列（在 `queueLock()` 内调用 `vkQueueWaitIdle`）。
- **孪生设备**：当你的设备没有这样的队列，但在 Windows 上启用了 `VK_KHR_external_memory_win32` 和
  `VK_KHR_external_semaphore_win32`，或在其他系统上启用了 `VK_KHR_external_memory_fd` 和 `VK_KHR_external_semaphore_fd`
  时。引擎会在同一块 GPU 上创建第二个设备，_FFmpeg_ 在那里解码，每张图像再导入你的设备。你的队列仍然完全归你所有。

无论哪种方式，都要在销毁设备或它的实例之前释放每个播放器。

> [!IMPORTANT]
> 4:2:2、4:4:4 和 12 位视频只能通过 _libplacebo_ 在 GPU 上解码，它会把每种解码后的布局都转换为 SDR RGBA（HDR
> 会做色调映射）。它要求解码设备启用
> `hostQueryReset`、`runtimeDescriptorArray`、`shaderStorageImageArrayNonUniformIndexing` 和
> `maintenance4`，在你自己的设备上解码时还需要 `queueFamily()` 中有第二个队列；当 GPU
> 支持这些特性时，孪生设备会自行启用它们。没有 _libplacebo_ 时，只有 4:2:0 的流（8 位和 10 位）能在 GPU
> 上解码，引擎会用自己的着色器转换它们。

## 3.4 空间音频
在构建播放器之前，用 `PlayerAPI.alEngine(true)` 创建引擎；空间模式在整个生命周期内固定不变。
立体声和环绕声音频会折叠为立体声（单声道保持单声道），并通过输出端（sink）播放，也就是带位置的单声道音源。普通的
`alEngine()` 会在一个没有位置的音源上播放一切，而 Java Sound 不支持空间音频（它返回 `false`）。

引擎一开始只有一个主输出端，使用 `Mix.MONO`，没有位置。传入一个 `SpatialAudio` 可以把它放到世界中，传入 `null`
则回到普通播放，没有位置也没有效果。音量、静音、速度、暂停和 `sync` 作用于每个输出端。

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

请在宿主的声音执行器上创建、更新和释放引擎，并确保它的 OpenAL
上下文是当前上下文。设备、上下文和听者归你所有，它们的生命周期必须比使用它们的播放器更长。

- `FFMediaPlayer`
  使用它自己的线程，所以上下文必须对整个进程是当前上下文。只按线程（线程局部）设置当前上下文的宿主不受支持。
- 引擎会拒绝不同的或缺失的上下文，也绝不会切换或重建你的上下文。
- 在设备重新加载之前释放播放器，然后在新的上下文中创建新的引擎。
- `FFMediaPlayer.release()`
  会先停止并等待（join）它的管线结束，再删除音源：请在销毁上下文之前调用它，绝不要在该管线的回调中调用。

`SpatialAudio` 会拒绝 OpenAL 浮点数无法容纳的位置、任何不满足 `0 < referenceDistance < maxDistance`
的距离，以及负的衰减系数（rolloff，为 0 时关闭衰减）。如何衰减取决于你的宿主的距离模型；API
绝不会改动它、听者或音源速度，所以 `maxDistance` 并不总是意味着静音。

### 输出端：立体声对与额外扬声器
一次解码就能供给所有输出端，所以立体声对或额外的扬声器都不需要第二次下载或解码。每个输出端播放一种
`ALEngine.Mix`：`LEFT`、`RIGHT` 或
`MONO`（两者的平均值）。在单声道媒体上，每种混音听起来都一样，所以立体声对绝不会变成无声。

```java
// A STEREO PICTURE: THE PRIMARY TURNS INTO THE LEFT EDGE AND A NEW SINK PLAYS THE RIGHT ONE
final ALEngine.Sink left = player.sinks().get(0);
left.mix(ALEngine.Mix.LEFT);
final ALEngine.Sink right = player.addSink(ALEngine.Mix.RIGHT);
left.spatialAudio(new SpatialAudio(leftX, y, z, 8.0f, 64.0f, 1.0f, false, environment));
right.spatialAudio(new SpatialAudio(rightX, y, z, 8.0f, 64.0f, 1.0f, false, environment));

// A SPEAKER BLOCK: ONE MORE SINK AT ITS OWN POSITION, RELEASED WHEN THE BLOCK GOES AWAY
final ALEngine.Sink speaker = player.addSink(ALEngine.Mix.MONO);
speaker.spatialAudio(new SpatialAudio(speakerX, speakerY, speakerZ, 8.0f, 64.0f, 1.0f, false, environment));
speaker.release();
```

- 主输出端持有 `player.audioSource()`，驱动时钟，存活时间与引擎相同（它的 `release()` 返回 `false`）。`player.sinks()`
  会把主输出端排在第一位；没有空间 OpenAL 引擎时，`sinks()` 返回空列表，`addSink(...)` 返回 `null`。
- 每个输出端都排队相同的采样，并且一起受控，所以立体声对能保持采样级对齐。在播放过程中添加输出端，
  或在立体声媒体上更改混音，会让队列重新与主输出端对齐，伴随一次极短的暂停。
- 每个输出端都有自己的 `spatialAudio(...)`：环境适配器拿到的是该输出端的音源，`sink.release()`
  会在删除音源之前先重置它。释放播放器会释放所有输出端。
- 请在声音执行器上、上下文为当前上下文时添加、更改和释放输出端；它们的查询方法（`source()`、`mix()`、`spatialAudio()`、
  `released()`）不需要上下文。
- 宿主可以在自己的声音系统中使用输出端的音源，并更改它的增益、音高和位置，但绝不能播放、排队、出队或删除它。
  新的输出端以引擎的增益和音高开始。

### 环境处理器
`SpatialAudio` 的最后一个参数是可选的 `SpatialAudio.Environment`，用来把你自己的效果（例如遮挡或混响）应用到每个 OpenAL
音源上。它是对接空间音效模组的入口：在你的模组中写一个小适配器，把每个音源转交给它们，
并且只在该模组存在时加载这个适配器。

```java
final SpatialAudio.Environment environment = new SpatialAudio.Environment() {
    @Override
    public void process(final int source, final SpatialAudio audio) {
        // EVERY spatialAudio(...) UPDATE: APPLY YOUR WHOLE ENVIRONMENT (EFX FILTERS AND SENDS) TO source
    }

    @Override
    public void reset(final int source) {
        // THE PROCESSOR IS REPLACED, REMOVED OR THE SINK IS RELEASED: REMOVE YOUR EFFECTS FROM source
    }
};
player.spatialAudio(new SpatialAudio(x, y, z, 8.0f, 64.0f, 1.0f, false, environment));
```

- 在多次更新之间保持同一个稳定的处理器实例，并在宿主的声音执行器上、上下文为当前上下文时调用 `spatialAudio(...)`。
- 每次调用 `process` 之前，位置都会恢复，音源的滤波器和发送（send）都会被清除，所以你可以移动
  `AL_POSITION`，但必须在每次调用时应用完整的环境。
- 请在宿主中限制更新频率（而不是在处理器内部提前返回），播放器很多时，把它们分散到不同的 tick 中。
- 引擎只删除它的音源和缓冲区，绝不会删除处理器的滤波器或效果槽。
- 如果 `process` 或 `reset` 抛出异常，效果会被清除，异常会继续向上抛出；`reset` 失败也不会阻止音源在释放时被删除。
- `auxOnly = true` 要求只输出反射声，但不会让直达声路径静音：需要完全静音时，请将播放器静音。
- 处理器只在你更新时运行，绝不会在解码过程中运行。基本的定位不需要 EFX；使用 EFX 的处理器需要一个支持 EFX 的设备。

### 验证
`SpatialAudioTest` 和 `ALSinkTest` 会用真实的 OpenAL
测试空间音频和输出端：参数、衰减、环境、异常、上下文、混音和欠载。它们需要 OpenAL 输出设备，解码相关的用例还需要
_FFmpeg_ 原生库。

## 3.5 同步播放
`PlayerAPI.serverPlayer()` 会构建一个 `ServerMediaPlayer`，这是一个不含媒体也没有引擎的时钟，在客户端和服务端都能运行。
它负责记录时间（启动、暂停、跳转、速度、重复播放和结束），每次变更都会让 `revision()` 递增。其余的归你负责：
谁来驱动时钟、快照如何送达客户端，以及你把位置保存在哪里。

```java
ServerMediaPlayer clock = PlayerAPI.serverPlayer();
clock.syncDuration(durationMs);
clock.start();
// ON EVERY SERVER TICK: SEND clock.snapshot() WITH YOUR OWN PACKET WHEN clock.revision() MOVED
MediaPlayer player = PlayerAPI.player(mrl, gfxSupplier, sfxSupplier);
player.sync(snapshot); // ON THE CLIENT, FOR EVERY SNAPSHOT RECEIVED
```

通过 `sync(PlayerState)`（或用于编码形式的 `sync(ByteBuffer)`）接收过快照的播放器，从那以后就会跟随时钟。它每 50 ms 会：

- 同步快照的状态：启动、暂停和停止。`BUFFERING` 快照（只有手动构建的快照才会携带）会像暂停一样保持不动。
- 采用它的重复播放设置和速度。
- 当 `drift()` 超过 `tolerance(ms)`（默认一秒）时，用 `seekQuick`（限频）进行校正。

最近收到的快照总是优先，所以请按顺序发送。`authority()` 返回该快照，`authorityTime()`
估算时钟现在所处的位置，`following()`
则表示播放器是否正在跟随某个时钟。校正绝不会改动速度，加载或缓冲时会跳过，在重复播放的媒体上则绕循环走较短的那条路。

在跟随时钟的播放器上调用控制方法，会在下一个 tick 被撤销，所以请用你的数据包把用户的控制操作发给时钟，
再让快照把结果带回来。逐帧步进会被拒绝，而音量、静音、缩放和空间音频始终只在本地生效。

在 `syncDuration(ms)` 或 `live(true)` 告诉时钟正在播放什么之前，时钟会停在原位（`start()`
之后为零）。请由一个已经打开媒体源的客户端发送一次时长（第一个正值生效），并在 `start()` 之后用 `syncTime(ms)`
恢复已保存的位置，因为 `start()` 会从零开始。没有时长或处于直播时，无法跳转（`canSeek()` 为 false）。`release()`
会冻结位置，并让时钟停在
`STOPPED`：丢弃它之前请发送最后这份快照，否则客户端会一直停留在上一份。会话结束时，释放对应的每个播放器。

### 快照格式
`MediaPlayer.PlayerState` 是一个固定 27 字节的大端序记录（版本、修订号、状态、时间、时长、速度、标志位）。
`PlayerState.read(ByteBuffer)` 只读取这些字节，不论缓冲区的字节序如何，并把其余数据留给你的传输层；它拒绝某份快照时，
缓冲区的读取位置不会移动。请自己核实每份快照的发送者：这个库不识别任何人。
