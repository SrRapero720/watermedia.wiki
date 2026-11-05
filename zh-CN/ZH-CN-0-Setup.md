# 0. 环境准备

在 Minecraft 环境中，这里的内容除了遵守 jar 的版本范围之外都不是必需的：把 WATERMeDIA 添加为编译期依赖，
按照[软件限制](ZH-CN-1-Startup#11-软件限制)中列出的范围把它声明为你模组的必需依赖，运行时由加载器提供它。客户端还需要安装 _WATERMeDIA:
Binaries_（见 [Binaries 与 FFmpeg](#01-binaries-与-ffmpeg)）。

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compileOnly "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.0
}
```

在自定义 Java 应用或 Java 游戏中，运行环境必须提供：

```gradle
repositories {
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.SrRapero720:watermedia:$watermedia_version"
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
- 独立启动器会把这个 JAR 解压到临时文件，加入重新启动的 JVM
  的类路径，并按需下载它列出的其他运行时库；缓存或下载的库只有在与构建时固定的 SHA-256 一致时才会加入类路径。
- 嵌入 WATERMeDIA 的应用自带它自己的类路径。开发时的 Gradle 依赖并不能证明某个 Minecraft 安装会提供其他库。
- Binaries JAR 内嵌并重定位了它的 _XZ_ 依赖，WATERMeDIA JAR 则自带 _JavaCPP_ 和 _FFmpeg_ 绑定。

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
> 可配置项：`codecs.ffmpeg.disable`、`customPath`、`hardwareAccel`、`analyzeDuration`、`probeSize`、`trackPacketReads`、
> `cache` 和 `cacheMaxResponse`。请查看 `config/watermedia.toml` 中它们的注释。

_WATERMeDIA: Binaries_ 依赖 WATERMeDIA 并随它一起加载，在配置之后、网络、编解码器和播放器模块之前准备好原生库。

- Minecraft 客户端必须安装它；专用服务器可以不装，因为它在那里什么都不提供。
- 嵌入 Java API 的应用也可以不装，仍能保留图片解码和不依赖原生库的平台解析器；但会失去视频解码以及由 _yt-dlp_
  支持的平台。
- 禁用 _FFmpeg_（`codecs.ffmpeg.disable`）会跳过解压。
- 原生库路径在整个进程生命周期内保持发布状态，Binaries 也没有单独的初始化或关闭 API。
- _yt-dlp_ 和 _BotGuard_ 会在首次使用时下载，并在运行前完成校验。系统属性 `watermedia.ytdlp.binary` 和
  `watermedia.botguard.binary` 可以改为指向你自己的可执行文件。

自定义的 _FFmpeg_ 构建放在 `codecs.ffmpeg.customPath` 中：这是一个存放原生库的文件夹，而不是 `ffmpeg.exe` 程序。
它们可以使用 GPL、LGPL 或任何其他已声明的许可证和版本：加载器检查的是所需的原生能力，而不是版本或许可证白名单，
并且只对内置的原生库校验完整性。它们仍然需要与 WATERMeDIA 所用 Java API 兼容的 JNI 绑定，以及与内置构建相同的 TLS
支持（见 [HTTPS 信任与凭据](ZH-CN-2-Managing-links#25-https-信任与凭据)）。

## 0.2 配置

> [!NOTE]
> 每个字段都可以配置，并且自带说明：它在 `config/watermedia.toml`
> 中的注释就是它工作方式的文档，取什么值由你决定。本指南的每个章节都会列出影响该章节的字段。

WATERMeDIA 会把设置写入工作目录下的 `config/watermedia.toml`，每个字段上方都有一条注释。默认值开箱即用，
启动时读取的字段会在下次启动时生效；当某个后端看起来不可用时，首先应该检查的就是这个文件。

- `codecs.*`：_FFmpeg_、硬件解码和图片解码器。
- `player.*`：默认画质和缓存。
- `platforms.*`：成人内容、搜索和平台账号。
- `network.*`：文件服务器和网络请求。
