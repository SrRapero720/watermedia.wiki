# 0. SETUP
On Minecraft just add WATERMeDIA and _WATERMeDIA: Binaries_ as dependencies (see
[Binaries and FFmpeg](#01-binaries-and-ffmpeg)) and declare WATERMeDIA as required in your mod, within the ranges in
[software restrictions](EN-US-1-Startup#11-software-restrictions); the loader provides them at runtime.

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

On custom Java applications or Java games, the environment must provide:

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

| Engine | Extra runtime libraries |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` and `lwjgl-opengl`, with their natives |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` and `lwjgl-shaderc` (shaders compile at runtime), with their natives (`lwjgl-vulkan` only has natives on macOS; Windows and Linux use the system's Vulkan) |
| `ALEngine` | _LWJGL_ `lwjgl` and `lwjgl-openal`, with their natives |
| `JFXEngine` | A JavaFX 13+ runtime |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Nothing extra: the JDK covers them |

- On Forge, NeoForge and Fabric, WATERMeDIA bundles _WATERCoNFIG_ as a nested JAR, and the game already ships the other
  libraries.
- The standalone launcher downloads the libraries it's missing when they're needed, and only uses the ones that match
  the SHA-256 pinned at build time.
- An embedding app brings its own classpath: compiling in development doesn't mean a Minecraft installation ships those
  libraries.
- Binaries carries _XZ_ inside, and WATERMeDIA carries the _JavaCPP_ and _FFmpeg_ bindings.

The _FFmpeg_ natives cover these platforms; pictures decode everywhere Java runs.

| Architecture | Windows | Linux | macOS | Android |
| --- | --- | --- | --- | --- |
| x86_64 | ✅ | ✅ | ✅ | ⛔ |
| aarch64 | ⛔ | ✅ | ✅ | ⛔ |

> [!WARNING]
> There are no _FFmpeg_ natives for Windows on ARM64 or for Android: pictures still decode there, video and audio don't
> play, and an installed Binaries fails the startup unless `codecs.ffmpeg.disable` is on.

## 0.1 BINARIES AND FFMPEG
> [!IMPORTANT]
> Hardware video decoding needs a GPU and driver that decode that codec: NVIDIA (CUDA), Intel (QSV), AMD (AMF), Direct3D
> 11 or 12 on Windows, VideoToolbox on macOS, VAAPI, VDPAU or DRM on Linux, or [Vulkan](EN-US-3-Playing-media#vulkan-decoding). Anything
> else, or a GPU that can't keep up, decodes in software, and `codecs.ffmpeg.hardwareAccel = false` always does.

> [!NOTE]
> Configurable: `codecs.ffmpeg.disable`, `customPath`, `hardwareAccel`, `analyzeDuration`, `probeSize`,
> `cache` and `cacheMaxResponse`. See their comments in `config/watermedia.toml`.

_WATERMeDIA: Binaries_ loads with WATERMeDIA and prepares the natives before the network, the codecs and the player.

- Minecraft clients require it; dedicated servers can skip it, since it provisions nothing there.
- Apps embedding the Java API can skip it too and keep image decoding and the native-free platform resolvers; they lose
  video decoding and the platforms backed by _yt-dlp_.
- Disabling _FFmpeg_ (`codecs.ffmpeg.disable`) skips the extraction.
- Binaries has no API to start or shut it down: the native files stay in place for the whole process.
- _yt-dlp_ and _BotGuard_ download on first use and are verified before they run. The system properties
  `watermedia.ytdlp.binary` and `watermedia.botguard.binary` point at your own executables instead.

For your own _FFmpeg_ build (a _GPL_ one with _x264_, for example), put the folder with its shared libraries in
`codecs.ffmpeg.customPath`. It needs every library WATERMeDIA loads, from one _FFmpeg_ 9 build: `avutil-61`,
`swresample-7`, `avcodec-63`, `avformat-63`, `swscale-10` and `avfilter-12` (`.dll` files on Windows, `libavutil.so.61`
or `libavutil.61.dylib` and so on elsewhere). Then it loads in one of two ways:

- Libraries alone: they run under the bindings of _WATERMeDIA: Binaries_, so nothing gets compiled. This works on
  Windows and Linux, and a Windows build needs Vulkan and every other DLL it uses on the `PATH`.
- A complete native set: the libraries plus every `jni*` file of their JavaCPP bindings, built from the same presets as
  WATERMeDIA. It loads on its own on any platform, even without Binaries.

A folder missing a library or holding only part of the `jni*` files is skipped with a warning, and the bundled build
loads. Builds without the WATERMeDIA network patches refuse links that need cookies or a login (see
[HTTPS trust and credentials](EN-US-2-Managing-links#25-https-trust-and-credentials)). WATERMeDIA only verifies the integrity of the bundled
natives.

## 0.2 CONFIGURATION
> [!NOTE]
> Every field explains itself in its comment and the values are your call. Each section of this guide lists the
> fields that shape it.

WATERMeDIA writes its settings to `config/watermedia.toml` under the working directory, with a comment above every field.
The defaults work out of the box, fields read at startup apply on the next launch, and when a backend looks unavailable this
file is the first place to check.

- `codecs.*`: _FFmpeg_, hardware decoding and the picture decoders.
- `player.*`: the default quality, the caches and the site lists.
- `platforms.*`: mature content, search and platform accounts.
- `network.*`: the file server and web requests.

