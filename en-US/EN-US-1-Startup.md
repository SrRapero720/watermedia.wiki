# 1. STARTUP

On popular, natively supported modloaders such as Forge, NeoForge and Fabric, the loader starts WATERMeDIA for you: you
don't need to follow this section.

**EXAMPLE:**
```java
import org.watermedia.WaterMedia;

WaterMedia.start("My application", temporaryDirectory, workingDirectory, true);
boolean ready = WaterMedia.loaded(); // true ONCE EVERY MODULE FINISHED; CHECK THE CAPABILITY YOU NEED TOO
String module = WaterMedia.loading(); // MODULE CURRENTLY LOADING
int step = WaterMedia.step(); // CURRENT LOADING STEP
int steps = WaterMedia.steps(); // TOTAL LOADING STEPS
```

It loads, in this order:
- Configuration (`watermedia.toml`)
- Binaries (only when its JAR is present)
- `NetworkAPI`
- `CodecsAPI`
- `PlayerAPI`

So `steps()` is 5 with Binaries and 4 without, and `loading()`, `step()` and `steps()` are safe to poll from any thread
for a loading screen.

- `start` loads every module once for the life of the process. Nothing ever unloads: there's no stop, a second `start`
  throws, and a failed start can't be retried in the same process.
- A null temporary directory becomes `<java.io.tmpdir>/watermedia` and a null working directory the current one. The
  last argument picks the client environment; client-only modules (Binaries, codecs, player) skip their startup on a
  dedicated server.
- Optional parts (the file server, _FFmpeg_) log their failure and stay off while the load finishes, so check the
  capability you need, such as `CodecsAPI.ffmpegLoaded()`.
- Any other failure (the configuration, an installed Binaries module) makes `start` throw `IllegalStateException` with
  that failure as its cause, and `loaded()` stays false.
- `start` refuses to run from a WATERMeDIA worker thread, so never call it from one of its callbacks.

Each API knows by itself whether its module loaded:

- `PlayerAPI.mrl` and the players from `PlayerAPI.player` throw `IllegalStateException` until the player module starts,
  and always do on dedicated servers.
- `NetworkAPI.upload` throws until the network module starts. It also rejects anything that isn't an existing file right
  away; an unreachable or misconfigured remote server fails the returned status instead.
- `PlatformAPI` needs no startup: its registry is static and `register`, `fetch` and `search` work anytime. Handlers
  that need Binaries (YouTube, _yt-dlp_) fail with their own `PlatformException` until it loads, and always on dedicated
  servers; without the Binaries JAR they don't exist, so `fetch` returns null for their links.
- Pure Java image decoding through `CodecsAPI`, `ServerMediaPlayer`, `MathUtil` and `MathEases` need no startup at all.

A player owns the engines created by the suppliers you pass to `PlayerAPI.player`. Create engines lazily through
suppliers, so an unavailable source can't leak preallocated native resources. Your app owns its OpenGL, Vulkan and
OpenAL contexts: release every player on the right host context before tearing those contexts down, and create new
engines after a device or context reload. Native libraries never unload and can't switch versions inside a running JVM.

## 1.1 SOFTWARE RESTRICTIONS

### Blocked launchers

The Minecraft bootstraps refuse to start when _TLauncher_ launched the game. They spot it through its injected skin mod,
classes, files on the class path, JVM options, threads and parent processes, and fail naming the evidence; leftovers of
an old install in the game directory or the user profile only log a warning. Embedding apps skip this check.

### Compatible versions

Forge, NeoForge and Fabric load WATERMeDIA on clients and dedicated servers, and reject Minecraft versions outside this
list:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 or newer 40.x | ⛔ | 0.14 or newer 0.x |
| 1.19.2 | 43.5.0 or newer 43.x | ⛔ | 0.14 or newer 0.x |
| 1.20.1 | 47.4.2 or newer 47.x | ⛔ | 0.14 or newer 0.x |
| 1.21.1 | 52.1.1 or newer 52.x | 21.1.0 or newer 21.1.x | 0.14 or newer 0.x |
| 1.21.11 | 61.0.5 or newer 61.x | 21.11.0 or newer 21.11.x | 0.14 or newer 0.x |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 or newer 0.x |
| 26.2 | 65.x | 26.2.0.x | 0.14 or newer 0.x |

- On Minecraft, Java 17 up to 25 is accepted.
- WATERMeDIA and Binaries accept each other from 3.0.0 up to (not including) 3.1.0; older 3.0.0 BETA builds are
  rejected.
- Fabric can't limit a dependency to clients, so its bootstrap requires Binaries on clients and its manifest rejects
  incompatible Binaries versions.

## 1.2 PUBLIC AND INTERNAL PACKAGES

The public API is the packages `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` and
`api.util`, without their subpackages. Everything else is internal: codec readers, encoders and chunk structures, player
queues and caches, the built-in platforms, the bootstrap, `org.watermedia.tools` and the bundled _FFmpeg_ bindings.
Binaries also uses `org.watermedia.tools` for its digest, file and JSON utilities.

The JAR declares no Java module, so no loader blocks internal packages; treat the boundary as the contract anyway and
use the public entry points, such as `PlayerAPI.player` and `PlatformAPI.fetch`, instead of the internal classes behind
them. Contributors can run `gradle javadocInventory` from the project root to list missing public-method docs with file
names and line numbers; it only reports, and only checks the public packages listed in `public_packages` of
`gradle.properties`.

> [!WARNING]
> `CodecsAPI` is experimental: `decode`, `reader`, `sniff` and `encoder`, plus the `ImageReader`, `Encoder` and filters
> they hand out, can change or break in any update without following the version schema, so don't use them in your mods
> yet. The media players already use the codecs for you, and the status checks (`ffmpegLoaded()`, `ffmpegError()`,
> `vulkanDecode()`) are safe to call.

## 1.3 DIAGNOSTICS AND EXAMPLES

The project loggers are `watermedia` and `watermedia_binaries`; set those names to DEBUG for diagnostics.

- Project log messages show media links in full, so paths and IDs stay useful for debugging. They mask link passwords
  (`user:password@`), bare JWT tokens, `Authorization` and `Cookie` values, Minecraft session arguments and
  secret-looking `key=value` pairs (the app's log uploads go through the same filter). Exception traces carrying a
  secret keep their type, stack, causes and suppressed failures as sanitized text.
- Nothing is aggregated per time window: an anomaly that can repeat (a short frame buffer, a refused layout, a failing
  callback, a rejected upload) is logged on its first occurrence in each engine, player, server or cache and then stays
  quiet, and slow playback iterations are counted and reported once when the run ends.
- _FFmpeg_ still writes its own native log lines to the process error output, outside the project loggers and their
  redaction; routing them through the project logger is ready but disabled until macOS and Linux are validated.
- `-Dwatermedia.glchecks=true` turns on OpenGL error checks in the engine's upload path.

`src/test/java/org/watermedia/ApiGuideExample.java` compiles factory usage for every graphics and audio engine and both
sides of synchronized playback, the clock and a follower. Its image decoding example, which filters every frame through
a `DownscaleFilter`, runs in `ApiGuideExampleTest`; GUI, audio-device and Minecraft behavior needs the matching host
integration. The regular playback and spatial test suites cover real _FFmpeg_ and OpenAL behavior separately. Test runs
started with `-Prequire_natives=true` (the CI native jobs) fail instead of skipping when the _FFmpeg_ natives are
missing.

