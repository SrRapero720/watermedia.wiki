# 1. STARTUP
On Forge, NeoForge and Fabric the loader starts WATERMeDIA for you: skip this section.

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

`steps()` is 5 with Binaries and 4 without. You can read `loading()`, `step()` and `steps()` from any thread for a
loading screen.

- `start` runs once per process: there's no stop, a second `start` throws and a failed start can't be retried.
- With null, the temporary directory is `<java.io.tmpdir>/watermedia` and the working one is the current one. The last
  argument tells whether it's a client; on dedicated servers Binaries, the codecs and the player don't start.
- If an optional part fails (the file server, _FFmpeg_), it stays off and the load goes on: check what you need, such as
  `CodecsAPI.ffmpegLoaded()`.
- Any other failure (the configuration, an installed Binaries) makes `start` throw `IllegalStateException` with that
  failure as its cause, and `loaded()` stays false.
- Never call `start` from a WATERMeDIA thread or callback: it refuses.

Each API knows whether its module loaded:

- `PlayerAPI.mrl` throws `IllegalStateException` until the player starts, and always on dedicated servers.
- `NetworkAPI.upload` throws until the network starts or when it isn't given an existing file; a down or misconfigured
  server shows up in the status it returns.
- `PlatformAPI` needs no startup: `register`, `fetch` and `search` always work. Platforms that use Binaries (YouTube,
  _yt-dlp_) fail with `PlatformException` until it loads, and always on dedicated servers; without the Binaries JAR,
  `fetch` returns null for their links.
- Pure Java image decoding through `CodecsAPI`, `ServerMediaPlayer`, `MathUtil` and `MathEases` need no startup.

The player owns the engines your suppliers create. Pass suppliers, not engines you already built: if the source isn't
there, nothing native is left hanging. The OpenGL, Vulkan and OpenAL contexts are yours: release every player before
destroying them, and create new engines when you reload a device or a context. Natives never unload or switch versions
while the JVM runs.

## 1.1 SOFTWARE RESTRICTIONS
### Blocked launchers
WATERMeDIA doesn't start on Minecraft when _TLauncher_ launched the game, and the error says what gave it away.
Leftovers of an old install only log a warning, and embedding apps skip this check.

### Compatible versions
Forge, NeoForge and Fabric load WATERMeDIA on clients and dedicated servers of these versions, and reject the rest:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 or newer 40.x | ⛔ | 0.14 or newer 0.x |
| 1.19.2 | 43.5.0 or newer 43.x | ⛔ | 0.14 or newer 0.x |
| 1.20.1 | 47.4.2 or newer 47.x | ⛔ | 0.14 or newer 0.x |
| 1.21.1 | 52.1.1 or newer 52.x | 21.1.0 or newer 21.1.x | 0.14 or newer 0.x |
| 1.21.11 | 61.0.5 or newer 61.x | 21.11.0 or newer 21.11.x | 0.14 or newer 0.x |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 or newer 0.x |
| 26.2 | 65.x | 26.2.0.x | 0.14 or newer 0.x |
| 26.3 | 66.x | 26.3.0.x | 0.14 or newer 0.x |

- On Minecraft, Java 17 up to 25 is accepted.
- WATERMeDIA and Binaries accept each other from 3.0.0 up to (not including) 3.1.0; old 3.0.0 BETA builds don't.
- Fabric can't require a dependency only on clients, so there the bootstrap requires Binaries on clients.

## 1.2 PUBLIC AND INTERNAL PACKAGES
The public API is the packages `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` and
`api.util`, without their subpackages. Everything else is internal.

Nothing blocks you from the internals, but please use the public entry points, such as `PlayerAPI.player` and
`PlatformAPI.fetch`, and don't touch what's behind them. If you contribute, `gradle javadocInventory` lists the public
methods without docs.

> [!WARNING]
> `CodecsAPI` is experimental: `decode`, `reader`, `sniff`, `encoder` and the readers, encoders and filters around them
> can change in any update, without following the version schema. Don't use them in your mods yet; the players
> already use them for you. The status checks (`ffmpegLoaded()`, `ffmpegError()`, `vulkanDecode()`) are safe to use.

## 1.3 DIAGNOSTICS AND EXAMPLES
The project loggers are `watermedia` and `watermedia_binaries`; set those names to DEBUG for diagnostics.

- Logs show links in full so they help when debugging, but they hide secrets: link passwords, JWT tokens,
  `Authorization`, `Cookie`, the Minecraft session and any `key=value` that looks secret. The app's log uploads go
  through the same filter.
- A problem that repeats (a short buffer, a refused layout, a failing callback, a rejected upload) is logged only the
  first time in each engine, player, server or cache. Slow iterations are counted and reported once at the end.
- _FFmpeg_ still writes its own logs to the error output, outside the project loggers and their secret filter.
- Every exception message and error line carries a code such as `(wm_err:0720)`. Each code is a `WaterMedia.ERR_*`
  constant that names one place in WATERMeDIA, so quote it in bug reports; the app's **Upload Logs** lists the ones
  it finds.
- `-Dwatermedia.glchecks=true` turns on OpenGL error checks when uploading frames.

`src/test/java/org/watermedia/ApiGuideExample.java` has compiling examples for every engine and for synchronized
playback (clock and follower); the image one runs in `ApiGuideExampleTest`. If you contribute, `-Prequire_natives=true`
makes the tests fail instead of skipping when the _FFmpeg_ natives are missing.

