# 3. PLAYING MEDIA

> [!NOTE]
> Configurable: `player.defaultQuality`, `player.cacheBudget`, `player.watertx.cache` and
> `player.watertx.texturesBudget`. See their comments in `config/watermedia.toml`.

## 3.1 CREATING AND CONTROLLING A PLAYER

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

`player` returns null when the source is still fetching, the index is invalid, the needed backend is unavailable or
construction throws an `Exception`; an `Error` propagates. Check the MRL status before deciding to retry.

- Suppliers run only when needed, and images never call the audio supplier.
- A supplier returning null omits that output, such as `() -> null` as the graphics engine for audio-only playback.
- Never share an engine between players.

`TxMediaPlayer` plays supported images and animations, `FFMediaPlayer` plays audio and video through _FFmpeg_, and
`ServerMediaPlayer` is a sync clock with no decoding or native engines.

All three players share the same controls. The playback controls return `true` when the call took effect and `false`
when it was refused: impossible right now, after `release()` or a speed out of range; the output settings return
nothing.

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

Call `speed(...)` where the audio context is current: the player clock only follows a rate the audio engine took.
Scaling and level of detail work on the supported pixel layouts, and the built-in graphics engines don't accept
compressed BC textures yet.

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

- A listener runs on whichever thread drove the change: a playback thread, the shared sync ticker, or the caller of
  `status()`, `time()` or `texture()` on image players whose clock resolves the end lazily.
- It never runs while the player holds one of its locks, nor on a playback thread `release()` is waiting for.
  `release()` delivers its `STOPPED` once it finishes and the engines are freed, so nothing of the player is still
  pending when that callback runs.

| Player state | Meaning |
| --- | --- |
| `WAITING` | Created and waiting for startup conditions. |
| `LOADING` | Loading or preparing media. |
| `BUFFERING` | Waiting for enough data to continue. |
| `PLAYING` | Playing media. |
| `PAUSED` | Paused and ready to resume. |
| `STOPPED` | Stopped and ready to start from the beginning. |
| `ENDED` | Reached the end of the media. |
| `ERROR` | Playback hit a failure. |

`Status.allows(next)` tells whether a pause, resume, buffering, end, stop or failure can move a status straight to
`next`. Starting, seeking and restarting take their own paths: a player leaves `LOADING` only when its pipeline opens
(or it stops or fails), a seek on `ENDED` or `STOPPED` restarts it, and `STOPPED` allows no direct move.

## 3.2 AUDIO TRACKS AND LANGUAGES

Dubbed videos and files with several audio streams play their original (or default) audio unless you ask for something
else. Platforms list a source's separate audio tracks with the original first, and inside a file or an HLS stream the
stream flagged as default wins.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- The pick order is: your `audioTrack(...)` pick, then `audioLanguage(...)`, then the original (the first separate
  track) or, without separate tracks, the file's default stream, then the first one. A language tag matches the same tag
  first, then the same language, so `es-MX` takes `es-419`, `es` or the `spa` a file carries. There's no automatic
  language: without `audioLanguage(...)` the original plays, never an automatic dub.
- `audioTracks()` lists one `AudioTrack(track, stream, name, lang)` per audio stream: the main input's first, then each
  separate track of `source().audioTracks()`. `track` is `AudioTrack.MAIN` or the separate track's index and `stream` is
  the _FFmpeg_ stream index inside it.
- A separate track that hasn't played yet shows as one `provisional()` entry (`stream` is -1) built from the platform's
  name and language, so listing never opens every dub up front. Once it plays, its real streams take its place. The list
  is an immutable snapshot any thread can read.
- `audioTrack(track)` returns `true` when the pick changed. A running player rebuilds its pipeline at the current time
  (a live stream restarts at its edge), and the pick survives quality switches and restarts. `audioTrack()` returns what
  plays now. Image and server players, and players without an audio engine, list nothing.

## 3.3 CHOOSING ENGINES

Vulkan development comes first; OpenGL stays supported as the secondary backend. Backend decisions belong in your
rendering layer.

| Factory | Host obligation |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | The executor runs tasks on the thread owning the OpenGL context and keeps being pumped every frame while playback or release may wait on it, once more after `release()` too. With both arguments null, the calling thread must own the context. Never move an engine between contexts. |
| `PlayerAPI.vkEngine(context)` | Supply a `VKContext` whose Vulkan objects and retirement mechanism outlive the engine: hold `queueLock()` around your own submits and presents, and run the `retire(...)` callbacks once your in-flight frames finish (all of them when the device goes away). To decode video on the GPU, see [Vulkan decoding](#vulkan-decoding). |
| `PlayerAPI.awtEngine(onFrame)` | Paint the published image from the AWT/Swing UI; hop the optional callback to the UI thread as needed. |
| `PlayerAPI.jfxEngine(onFrame)` | Needs a JavaFX 13+ runtime; bind the engine's image to your UI. Without it the factory throws `IllegalStateException` instead of a linkage error. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captures uploaded frames without a graphics context, handy for tests and image processing. Like every engine and media player it only exists on a client; a dedicated server can only create `ServerMediaPlayer` clocks. |
| `PlayerAPI.alEngine()` | The OpenAL context is already current and stays valid on the threads doing audio work. |
| `PlayerAPI.alEngine(true)` | Same OpenAL contract, playing through positional mono sinks (stereo pairs and extra speakers). |
| `PlayerAPI.jsEngine()` | A Java Sound device and line are available; no positional audio. |

> [!IMPORTANT]
> **OpenGL:** converting YUV and grayscale video on the GPU needs OpenGL 3.2 core (GLSL 150); without it the frames
> convert to BGRA on the CPU. Uploading straight from the decoding thread needs OpenGL 4.4 or `ARB_buffer_storage`;
> older drivers upload on the render thread through two pixel buffers.

> [!IMPORTANT]
> **Vulkan:** `queue()` must accept compute and transfer work.
> - **Zero copy:** decoded planes reach the GPU without a CPU copy when the device enables `VK_EXT_external_memory_host`
>   (`hostImportSupported()` returns true) and the plane buffer is aligned to `minImportedHostPointerAlignment()`;
>   otherwise the plane is copied through a staging buffer.
> - **Hardware YUV conversion:** 8-bit SDR NV12 and YUV 4:2:0, 4:2:2 and 4:4:4 frames with even sizes and no BT.2020
>   primaries convert in sampler hardware when the device enables `samplerYcbcrConversion` (Vulkan 1.1, `ycbcrSampler()`
>   returns true); every other layout uses a compute pass.
> - **Layouts:** besides 8-bit BGRA, RGBA, YUYV and UYVY, a layout needs plane formats that support sampling, linear
>   filtering and transfer writes, or it falls back to BGRA. RGB always falls back.
> - **GPU decoding:** see [Vulkan decoding](#vulkan-decoding).

Engine base classes are sealed: your integration supplies host contexts and executors, not custom engine
implementations. Engines manage their own playback resources, including textures, audio sources and buffers.

Every engine follows one lifecycle:

- `release()` is idempotent, must never run at the same time as the player feeding the engine, and leaves it inert:
  `released()` is true and `texture()` returns 0.
- The player checks `supports(format, bits)` before uploading and falls back to 8-bit BGRA when the engine declines a
  layout.
- Uploads never throw: a driver failure drops the frame with one logged error, and the last frame stays on screen.
- Software and headless engines expose a non-zero sentinel instead of a GPU handle, so only test the handle against 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` and `frameBytes` size each plane of an engine's `format()`,
  `width()`, `height()` and `bits()`, for example to budget its memory. Subsampled planes round up like _FFmpeg_, so odd
  sizes keep their last chroma column and row.

Color handling:

- The OpenGL and Vulkan engines convert YUV with the matrix (BT.601, BT.709 or BT.2020), range and chroma position each
  video declares. When it declares nothing they guess like _mpv_: BT.601 for SD frames (narrower than 1280 pixels and up
  to 576 lines tall), BT.709 otherwise.
- PQ and HLG HDR show as SDR, with BT.2020 colors mapped to BT.709 and highlights compressed so a 1000-nit peak reaches
  white.
- Engines on one OpenGL context or Vulkan device build that conversion once and share it. It goes away with the last
  engine's release work (the task `release()` queues on the OpenGL render executor, or the `VKContext.retire`
  callbacks), so release every engine and let that work run before destroying the context or device.
- Software engines get BGRA that _FFmpeg_ converts with the declared matrix and range, without HDR tone mapping.

OpenAL needs its original context current on every thread driving the player, the sync ticker included. The Java Sound
engine serializes its own calls, so it needs no extra locking, and reopens a wider line when an audio chunk exceeds the
line buffer, dropping whatever the old line still held.

> [!IMPORTANT]
> **OpenAL:** 4, 6, 7 and 8-channel audio needs `AL_EXT_MCFORMATS` on a plain engine (spatial engines fold everything to
> stereo), mono and stereo float and double samples need `AL_EXT_FLOAT32` and `AL_EXT_DOUBLE` (surround float comes with
> `AL_EXT_MCFORMATS`), and a clock that accounts for the device's output latency needs `AL_SOFT_source_latency`; without
> them the audio converts to what the device plays. [Environment processors](#environment-processors) that use EFX need
> `ALC_EXT_EFX`.

The standalone app (opening the WATERMeDIA JAR) renders with Vulkan unless the user picks OpenGL; when Vulkan is
unavailable it runs that launch on OpenGL and keeps the saved choice. `-Dwatermedia.engine=opengl` or
`-Dwatermedia.engine=vulkan` overrides the engine for one launch without saving it. The app keeps its engine, interface
scale (`0` follows the monitor, otherwise a factor from 1 to 3 in 0.25 steps, shown in Settings as `Auto`, `x1.0`,
`x1.25` and so on), CRT effect and click sound in `config/app.properties` under its working directory.

### Vulkan decoding

By default `VKContext.deviceInfo()` returns null and videos decode elsewhere, then upload from RAM. Override it with how
your device was created (the feature chain given to `vkCreateDevice`, kept allocated and unchanged while the device
lives, plus the enabled instance and device extensions and the queues created per family) and _FFmpeg_ decodes H.264,
H.265 and AV1 with Vulkan Video, while the engine samples the decoded images without a trip through RAM.

> [!IMPORTANT]
> Vulkan decoding needs:
> - A Vulkan 1.3 instance and device with `timelineSemaphore` and `synchronization2` enabled.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` and the decode extension of each codec to accelerate:
>   `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` or `VK_KHR_video_decode_av1`.
> - Spare queues on your device, or the external memory and semaphore extensions for a twin, both described below.
> - Natives with Vulkan Video (`CodecsAPI.vulkanDecode()` returns true) and `codecs.ffmpeg.hardwareAccel` on.

_FFmpeg_ then decodes in one of two places:

- **Your device**, when it also has queues _FFmpeg_ can own: a compute-capable queue (which also takes transfers) other
  than `queue()`, plus a video decode queue, with `queue()` created last in `queueFamily()`. Every other queue of every
  family goes to _FFmpeg_, which submits to them from its own threads, so while players exist you never touch those
  queues nor call `vkDeviceWaitIdle`; wait on your own queue instead (`vkQueueWaitIdle` under `queueLock()`).
- **A twin**, when your device has no such queues but enables `VK_KHR_external_memory_win32` and
  `VK_KHR_external_semaphore_win32` on Windows, or `VK_KHR_external_memory_fd` and `VK_KHR_external_semaphore_fd`
  elsewhere. The engine creates a second device on the same GPU with your feature chain and extensions, _FFmpeg_ decodes
  there, and the engine imports every decoded image into your device. Your queues stay your own.

Either way, release every player before destroying the device or its instance: _FFmpeg_ uses them, the twin included,
until its last decoder is gone.

> [!IMPORTANT]
> 4:2:2, 4:4:4 and 12-bit videos only decode on the GPU through _libplacebo_, which turns every decoded layout into SDR
> RGBA (HDR tone-mapped). It needs `hostQueryReset`, `runtimeDescriptorArray`,
> `shaderStorageImageArrayNonUniformIndexing` and `maintenance4` on the decoding device and, on your own device, a
> second queue in `queueFamily()`; a twin enables those features by itself when the GPU has them. Without _libplacebo_
> only 4:2:0 streams (8 and 10-bit) decode on the GPU, and the engine converts them with its own shaders.

## 3.4 SPATIAL AUDIO

Create an OpenAL engine with `PlayerAPI.alEngine(true)` before building the player. Spatial mode is fixed for the
engine's lifetime: _FFmpeg_ folds stereo and surround sources into stereo (the center channel reaches both sides, mono
sources stay mono) and the engine plays them through sinks, which are positional mono sources. The plain `alEngine()`
factory plays every channel on one dry, listener-relative source, though layouts the device can't play may still be
converted to the closest channel count. Java Sound returns `false` from spatial updates and exposes no native source.

The engine starts with one sink, the primary, playing dry, listener-relative `Mix.MONO` audio. Pass a `SpatialAudio`
state to place it in the world, or `null` to go back to dry, listener-relative playback. Volume, mute, speed, pause and
clock following (`sync`) don't depend on spatial settings and reach every sink.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Create the engine, update it and release it on the host's sound executor, with the original OpenAL context current. The
host owns the device, context and listener, and they must outlive every player using them.

- `FFMediaPlayer` uses private playback threads and, like ordinary `ALEngine` playback, currently needs the source's
  context to be the process-current context on those threads. Hosts that expose their audio context only through
  thread-local binding aren't supported: binding it on the caller's sound thread alone isn't enough.
- Native engine operations reject a different or missing context; they never switch or recreate the host's context.
- Release players before a device reload, then create new engines in the new context.
- `FFMediaPlayer.release()` interrupts and joins its playback pipeline before deleting the audio source; run it before
  the context is destroyed, never as a callback from that pipeline.

`SpatialAudio` validates finite positions OpenAL floats can hold, `0 < referenceDistance < maxDistance` and a finite,
non-negative rolloff; zero rolloff turns distance attenuation off. The host's distance model decides how these
parameters attenuate audio, and the API never touches the global distance model, the listener or the source velocity, so
`maxDistance` isn't a universal silence radius under every OpenAL model.

### Sinks: stereo pairs and extra speakers

One decode feeds every sink of a spatial engine, so a stereo picture or a speaker placed somewhere else costs no second
download or decode. Each sink plays one `ALEngine.Mix` of the decoded audio: `LEFT`, `RIGHT` or `MONO` (the average of
both). A mono source plays the same samples on every mix, so a stereo pair never goes silent on mono media.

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

- The primary sink owns `player.audioSource()`. It drives the media clock and lives as long as the engine; its
  `release()` returns `false`. `player.sinks()` lists the primary first, and both `sinks()` and `addSink(...)` give an
  empty list or `null` without a spatial OpenAL engine.
- Every sink queues the same samples, and play, pause, flush, speed and volume run as one batch on all of them, so a
  stereo pair stays sample aligned. Adding a sink during playback, or changing a mix on stereo media, rebuilds every
  queue on the primary's sample, which pauses the sinks for about one mixer update.
- Each sink has its own `spatialAudio(...)`: the environment adapter gets that sink's source in `process` and `reset`,
  and `sink.release()` resets it before deleting the source. Releasing the player releases every sink.
- Add, change and release sinks on the host's sound executor with the engine's context current, like every other spatial
  update. Their queries (`source()`, `mix()`, `spatialAudio()`, `released()`) need no context.
- A host may adopt a sink's source into its own sound system and write its gain, pitch and position, but it must never
  play, queue, unqueue or delete it: the engine owns its transport and buffers. A new sink starts at the engine's
  current gain and pitch.

### Environment processors

The last `SpatialAudio` argument is an optional `SpatialAudio.Environment` that applies your own effects, such as
occlusion or reverb, to each OpenAL source. It's the door for spatial sound mods: write a small adapter in your mod that
forwards each source to them, and load it only when that mod is present.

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

- Keep one stable processor instance between updates, and call `spatialAudio(...)` from the host's sound executor with
  the context current.
- Each update restores the original world position and clears the source's previous filters and auxiliary sends before
  calling `process`, so a processor may move `AL_POSITION` and must apply its full environment on every call.
- Throttle updates in the host instead of returning early inside the processor, and spread many players across ticks.
- The engine deletes only its own source and buffers, never the processor's filters or effect slots.
- If `process` or `reset` throws, the source effects are cleared and the exception propagates; a failing `reset` can't
  stop the source from being deleted during release.
- `auxOnly = true` asks the processor for reflected-only output; it doesn't silence the direct path by itself, so mute
  the player when you need strict silence.
- The processor only runs during your explicit updates, never from the _FFmpeg_ decode or playback loop. Basic
  positioning works without EFX; a processor using EFX needs a device that exposes it.

### Verification

`SpatialAudioTest` covers invalid argument rejection, real OpenAL source coordinates and attenuation, callback origin
restore, effect clearing, exception handling, mismatched contexts and late calls after release. It also generates a
stereo WAV and plays it through `FFMediaPlayer`, checking that the stereo decode reaches every sink as mono PCM in real
OpenAL buffers. `ALSinkTest` covers the sink set, the mixes in every sample type, batched controls, backpressure, sinks
joining on the primary's sample and underrun recovery. The device tests need an OpenAL output device, and the decoding
cases also need the _FFmpeg_ natives.

## 3.5 SYNCHRONIZED PLAYBACK

`PlayerAPI.serverPlayer()` builds a `ServerMediaPlayer`, a clock with no media or engines that runs on either side. It
owns the time math: start, pause, seek, speed, repeat and the loop wrap or `ENDED` transition run on the system clock,
and every successful change bumps `revision()`. The host owns everything else: who may drive the clock, how its
snapshots reach the clients and where its position is saved. Engines and players have no public constructors: every
instance comes from `PlayerAPI`.

```java
ServerMediaPlayer clock = PlayerAPI.serverPlayer();
clock.syncDuration(durationMs);
clock.start();
// ON EVERY SERVER TICK: SEND clock.snapshot() WITH YOUR OWN PACKET WHEN clock.revision() MOVED
MediaPlayer player = PlayerAPI.player(mrl, gfxSupplier, sfxSupplier);
player.sync(snapshot); // ON THE CLIENT, FOR EVERY SNAPSHOT RECEIVED
```

A player fed a snapshot through `sync(PlayerState)` (or `sync(ByteBuffer)` for the encoded form) follows the clock from
then on. Every 50 ms it:

- Mirrors the snapshot's status: start, pause and stop. A `BUFFERING` snapshot, which only a hand-built one carries,
  holds like a pause.
- Adopts its repeat and speed.
- Pulls playback back with a rate-limited `seekQuick` once `drift()` exceeds `tolerance(ms)` (one second by default).

The latest snapshot fed always wins, so send them in the order the clock produced them. `authority()` returns that
snapshot, `authorityTime()` extrapolates where the clock is now and `following()` tells whether a player follows one.
Correction never trims the playback speed; it skips correction while the player loads or buffers and takes the short way
around a loop boundary on repeating media.

A control called on a following player applies at once and is undone by the next tick that disagrees, so route user
controls to the clock through your own packets and let the snapshot carry the result. Frame stepping is refused while
following, and volume, mute, scaling and spatial audio always stay local.

The clock holds its position (zero after `start()`) until `syncDuration(ms)` or `live(true)` tells it which timeline it
runs on. Report the duration once from a client that opened the source (the first positive value wins for the clock's
lifetime and later different values are ignored), and restore a saved position with `syncTime(ms)` after starting the
clock, since `start()` restarts from zero. `canSeek()` is false and `seek(...)` returns `false` until a duration is
known, and always on a live session. `release()` freezes the position and leaves the clock `STOPPED` with a new
revision, so save and send that last snapshot before dropping it, or the players keep extrapolating the previous one.
Release each player when its host session ends.

### Snapshot format

`MediaPlayer.PlayerState` is a fixed 27-byte big-endian record (version, revision, status, time, duration, speed,
flags). `PlayerState.read(ByteBuffer)` consumes only those bytes and leaves trailing data for your transport; the
buffer's own byte order doesn't matter, and a rejected payload leaves the position untouched. Check who sent a snapshot
in your transport: the library never identifies peers.

