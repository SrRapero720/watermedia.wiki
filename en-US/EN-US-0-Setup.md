# 0. SETUP

On Minecraft environments nothing from here is required except following the version range of the jar: add WATERMeDIA as
a compile-time dependency, declare it as a required dependency of your mod within the ranges listed in
[software restrictions](EN-US-1-Startup#11-software-restrictions), and the loader provides it at runtime. Clients also need
_WATERMeDIA: Binaries_ installed (see [Binaries and FFmpeg](#01-binaries-and-ffmpeg)).

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compileOnly "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.0
}
```

On custom Java applications or Java games, the environment must provide:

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

| Engine | Extra runtime libraries |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` and `lwjgl-opengl`, with their natives |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` and `lwjgl-shaderc` (shaders compile at runtime), with their natives (`lwjgl-vulkan` only has natives on macOS; Windows and Linux use the system's Vulkan) |
| `ALEngine` | _LWJGL_ `lwjgl` and `lwjgl-openal`, with their natives |
| `JFXEngine` | A JavaFX 13+ runtime |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Nothing extra: the JDK covers them |

- On Forge, NeoForge and Fabric, WATERMeDIA bundles _WATERCoNFIG_ as a nested JAR, and the game already ships the other
  libraries.
- The standalone launcher extracts that JAR to a temporary file, adds it to the relaunched JVM's classpath and downloads
  the other runtime libraries it lists as needed; a cached or downloaded library joins the classpath only when it
  matches the SHA-256 pinned at build time.
- An embedding app brings its own classpath. Development Gradle dependencies don't prove a Minecraft installation ships
  the other libraries.
- The Binaries JAR embeds and relocates its _XZ_ dependency, and the WATERMeDIA JAR carries its _JavaCPP_ and _FFmpeg_
  bindings.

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
> `trackPacketReads`, `cache` and `cacheMaxResponse`. See their comments in `config/watermedia.toml`.

_WATERMeDIA: Binaries_ needs WATERMeDIA and loads with it, provisioning the natives right after the configuration and
before the network, codecs and player modules.

- Minecraft clients require it; dedicated servers can skip it, since it provisions nothing there.
- Apps embedding the Java API can skip it too and keep image decoding and the native-free platform resolvers; they lose
  video decoding and the platforms backed by _yt-dlp_.
- Disabling _FFmpeg_ (`codecs.ffmpeg.disable`) skips the extraction.
- The native paths stay published for the life of the process, and there's no separate Binaries init or shutdown API.
- _yt-dlp_ and _BotGuard_ download on first use and are verified before they run. The system properties
  `watermedia.ytdlp.binary` and `watermedia.botguard.binary` point at your own executables instead.

Custom _FFmpeg_ builds go in `codecs.ffmpeg.customPath`: a folder with the native libraries, not an `ffmpeg.exe`
program. They may use GPL, LGPL or any other declared license and version: the loader checks the required native
capabilities, not a version or license allowlist, and verifies integrity only for the bundled natives. They still need
JNI bindings compatible with the Java API WATERMeDIA uses, plus the TLS support of the bundled build (see
[HTTPS trust and credentials](EN-US-2-Managing-links#25-https-trust-and-credentials)).

## 0.2 CONFIGURATION

> [!NOTE]
> Every field is configurable and describes itself: its comment in `config/watermedia.toml` is the documentation of how
> it works, and the values are your decision. Each section of this guide lists the fields that shape it.

WATERMeDIA writes its settings to `config/watermedia.toml` under the working directory, with a comment above every field.
The defaults work out of the box, fields read at startup apply on the next launch, and when a backend looks unavailable this
file is the first place to check.

- `codecs.*`: _FFmpeg_, hardware decoding and the picture decoders.
- `player.*`: the default quality and the caches.
- `platforms.*`: mature content, search and platform accounts.
- `network.*`: the file server and web requests.

