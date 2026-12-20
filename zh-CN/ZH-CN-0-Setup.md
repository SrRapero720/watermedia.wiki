# 0. 环境准备
在 Minecraft 上，只需把 WATERMeDIA 和 _WATERMeDIA: Binaries_ 添加为依赖（见
[Binaries 与 FFmpeg](#01-binaries-与-ffmpeg)），并在你的模组中按[软件限制](ZH-CN-1-Startup#11-软件限制)中的范围把 WATERMeDIA
声明为必需依赖；运行时由加载器提供它们。

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    // HEY NEWBIE CODER: implementation IN MODDING ENVIRONMENTS DOESN'T SHIP DEPENDENCIES IN YOUR BUILT JAR
    // AND IS NEEDED SO THE NEOFORGE OR FABRIC RUNTIME CAN LOAD THEM
    implementation "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.1
    implementation "com.github.SrRapero720:watermedia-binaries:$binaries_version" // FFMPEG, YT-DLP AND BOTGUARD, OPTIONAL
}
```

在自定义 Java 应用或 Java 游戏中，运行环境必须提供：

```gradle
repositories {
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.1
    implementation "com.github.SrRapero720:watermedia-binaries:$binaries_version" // FFMPEG, YT-DLP AND BOTGUARD, OPTIONAL
    implementation "com.github.SrRapero720:waterconfig:1.0.0.1" // MIN WATERCONFIG VERSION
    implementation "com.google.code.gson:gson:2.10" // MIN GSON VERSION
    implementation "org.apache.logging.log4j:log4j-api:2.26.1" // MIN LOG4J VERSION, PLUS THE BACKEND YOUR APP LOGS WITH
    implementation "org.joml:joml:1.10.8" // MIN JOML VERSION
    // LWJGL 3.3.6 MODULES, ONLY FOR THE ENGINES YOU USE (SEE THE TABLE BELOW)
}
```

| 引擎 | 额外的运行时库 |
| --- | --- |
| `GLEngine` | _LWJGL_ 的 `lwjgl` 和 `lwjgl-opengl`，以及它们的原生库 |
| `VKEngine` | _LWJGL_ 的 `lwjgl`、`lwjgl-vulkan` 和 `lwjgl-shaderc`（着色器在运行时编译），以及它们的原生库（`lwjgl-vulkan` 只在 macOS 上有原生库；Windows 和 Linux 使用系统自带的 Vulkan） |
| `ALEngine` | _LWJGL_ 的 `lwjgl` 和 `lwjgl-openal`，以及它们的原生库 |
| `JFXEngine` | JavaFX 13+ 运行时 |
| `AWTEngine`、`JSEngine`、`HeadlessGFXEngine` | 无需额外内容：JDK 已经涵盖 |

- 在 Forge、NeoForge 和 Fabric 上，WATERMeDIA 会把 _WATERCoNFIG_ 作为嵌套 JAR 打包，其他库则由游戏本身提供。
- 独立启动器会在需要时下载它缺少的库，并且只使用与构建时固定的 SHA-256 一致的库。
- 嵌入 WATERMeDIA 的应用自带类路径：开发时能编译通过，并不代表某个 Minecraft 安装会提供这些库。
- Binaries 内置了 _XZ_，WATERMeDIA 则自带 _JavaCPP_ 和 _FFmpeg_ 绑定。

_FFmpeg_ 原生库覆盖以下平台；图片在任何能运行 Java 的地方都能解码。

| 架构 | Windows | Linux | macOS | Android |
| --- | --- | --- | --- | --- |
| x86_64 | ✅ | ✅ | ✅ | ⛔ |
| aarch64 | ⛔ | ✅ | ✅ | ⛔ |

> [!WARNING]
> ARM64 上的 Windows 和 Android 都没有 _FFmpeg_ 原生库：在那里图片仍然能解码，但视频和音频无法播放，而且除非开启
> `codecs.ffmpeg.disable`，已安装的 Binaries 会导致启动失败。

## 0.1 BINARIES 与 FFMPEG
> [!IMPORTANT]
> 硬件视频解码需要能解码该编码格式的 GPU 和驱动：NVIDIA（CUDA）、Intel（QSV）、AMD（AMF），Windows 上的 Direct3D 11 或
> 12，macOS 上的 VideoToolbox，Linux 上的 VAAPI、VDPAU 或 DRM，或者 [Vulkan](ZH-CN-3-Playing-media#vulkan-解码)。其他情况，或者 GPU
> 跟不上时，会改用软件解码；`codecs.ffmpeg.hardwareAccel = false` 则始终使用软件解码。

> [!NOTE]
> 可配置项：`codecs.ffmpeg.disable`、`customPath`、`hardwareAccel`、`analyzeDuration`、`probeSize`、
> `cache` 和 `cacheMaxResponse`。请查看 `config/watermedia.toml` 中它们的注释。

_WATERMeDIA: Binaries_ 随 WATERMeDIA 一起加载，并在网络、编解码器和播放器之前准备好原生库。

- Minecraft 客户端必须安装它；专用服务器可以不装，因为它在那里什么都不提供。
- 嵌入 Java API 的应用也可以不装，仍能保留图片解码和不依赖原生库的平台解析器；但会失去视频解码以及由 _yt-dlp_
  支持的平台。
- 禁用 _FFmpeg_（`codecs.ffmpeg.disable`）会跳过解压。
- Binaries 没有用来启动或关闭它的 API：原生库文件在整个进程期间都保留在原处。
- _yt-dlp_ 和 _BotGuard_ 会在首次使用时下载，并在运行前完成校验。系统属性 `watermedia.ytdlp.binary` 和
  `watermedia.botguard.binary` 可以改为指向你自己的可执行文件。

使用自己的 _FFmpeg_ 构建（例如带 _x264_ 的 _GPL_ 构建）时，把存放其共享库的文件夹填到
`codecs.ffmpeg.customPath`。它必须包含 WATERMeDIA 加载的全部库，且来自同一个 _FFmpeg_ 9 构建：
`avutil-61`、`swresample-7`、`avcodec-63`、`avformat-63`、`swscale-10` 和 `avfilter-12`（Windows 上是 `.dll`
文件，其他系统上是 `libavutil.so.61` 或 `libavutil.61.dylib` 等）。之后它会以以下两种方式之一加载：

- 只有库：它们使用 _WATERMeDIA: Binaries_ 的绑定运行，所以无需编译任何东西。仅适用于 Windows 和 Linux，Windows
  构建需要支持 Vulkan，并且它用到的其他 DLL 必须位于 `PATH` 中。
- 完整的原生集：这些库加上其 JavaCPP 绑定的全部 `jni*` 文件，并且用与 WATERMeDIA 相同的 presets
  构建。它可以在任何平台上单独加载，即使没有 Binaries。

缺少某个库或只有部分 `jni*` 文件的文件夹会被忽略并给出警告，然后加载内置构建。没有 WATERMeDIA
网络补丁的构建会拒绝需要 Cookie 或登录的链接（见 [HTTPS 信任与凭据](ZH-CN-2-Managing-links#25-https-信任与凭据)）。WATERMeDIA
只校验内置原生库的完整性。

## 0.2 配置
> [!NOTE]
> 每个字段都在它的注释中自带说明，取什么值由你决定。本指南的每个章节都会列出影响该章节的字段。

WATERMeDIA 会把设置写入工作目录下的 `config/watermedia.toml`，每个字段上方都有一条注释。默认值开箱即用，
启动时读取的字段会在下次启动时生效；当某个后端看起来不可用时，首先应该检查的就是这个文件。

- `codecs.*`：_FFmpeg_、硬件解码和图片解码器。
- `player.*`：默认画质、缓存和网站黑白名单。
- `platforms.*`：成人内容、搜索和平台账号。
- `network.*`：文件服务器和网络请求。
