# 🦆 INTRODUCTION
WATERMeDIA is a library with a multimedia API to play, decode, encode and handle video,
audio and pictures. If you've used _ExoPlayer_ or _VLCJ_ it will feel familiar, but here everything comes ready: you
never fight with buffers, planes, byte order or strides.

It resolves media links (YouTube, Twitch, direct files and many more), decodes them and hands the
frames to your graphics engine (OpenGL, Vulkan, AWT, JavaFX) and the sound to your audio engine
(OpenAL, Java Sound). Pictures and animations go through our own pure-Java decoders; video and
audio go through _FFmpeg_, bundled in the companion mod _WATERMeDIA: Binaries_. It needs Java
17 or newer.

Every example in this guide is an integration fragment: variables such as `renderThread`,
`renderExecutor` or `mrl` come from your own code.

# 🪁 VERSION SCHEMA
> [!IMPORTANT]
> This schema doesn't apply to experimental APIs or internal code

Each number tells you what changed and whether it can break something.

**BUMPING SCHEMA**
``X.Y.Z-<channel>.W``
- ``X``: Full rewrite: everything you know about the library got scrapped and rebuilt from scratch
- ``Y``: Breaking changes: Refactors, renames, and API removals that might or will break your implementation
- ``Z``: Hotfix, Patch, Enhancements, new API and deprecation Annotations, nothing breaking.
- ``<channel>``: ALPHA or BETA channels, release doesn't use this version suffix
  - Note: sometimes it's left out on purpose, because some modloaders break version ranges with it.
- ``W``: ALPHA or BETA version drop, omitted when on the release channel

This is a WARRANTY that NO BREAKING CHANGES WILL BE COMMITTED ON ``Z`` BUMPS, so it is safe for you to require
watermedia in a range of ``[3.0.1,3.1)``

# 🗺 INDEX
Pick the path that matches what you're building.

## MINECRAFT: MODDERS ADDING VIDEO
1. [Setup](EN-US-0-Setup#0-setup): add the dependency and respect the version range.
2. [Software restrictions](EN-US-1-Startup#11-software-restrictions): supported Minecraft and loader versions.
3. [Managing links](EN-US-2-Managing-links#2-managing-links): turn a link into media sources.
4. [Creating and controlling a player](EN-US-3-Playing-media#31-creating-and-controlling-a-player).
5. [Choosing engines](EN-US-3-Playing-media#33-choosing-engines): OpenGL, Vulkan and OpenAL on the game's own contexts.
6. [Spatial audio](EN-US-3-Playing-media#34-spatial-audio): positional screens, stereo pairs and speakers.
7. [Synchronized playback](EN-US-3-Playing-media#35-synchronized-playback): every player watches the same moment.
8. [Uploading and downloading files](EN-US-4-Uploading-and-downloading-files#4-uploading-and-downloading-files): share files through the file server.

## DESKTOP APPLICATIONS
1. [Setup](EN-US-0-Setup#0-setup): Gradle dependencies, runtime libraries and [configuration](EN-US-0-Setup#02-configuration).
2. [Startup](EN-US-1-Startup#1-startup): start WATERMeDIA once and show a loading screen.
3. [Managing links](EN-US-2-Managing-links#2-managing-links) and [searching](EN-US-2-Managing-links#23-searching).
4. [Creating and controlling a player](EN-US-3-Playing-media#31-creating-and-controlling-a-player) and
   [audio tracks](EN-US-3-Playing-media#32-audio-tracks-and-languages).
5. [Choosing engines](EN-US-3-Playing-media#33-choosing-engines): AWT, JavaFX, OpenGL or Vulkan, plus OpenAL or Java Sound.
6. [Diagnostics and examples](EN-US-1-Startup#13-diagnostics-and-examples).

## CODE TOOLS
Command-line tools, bots, converters and services that work without a window.

1. [Setup](EN-US-0-Setup#0-setup) and [startup](EN-US-1-Startup#1-startup): what needs a start and what doesn't.
2. [Platforms](EN-US-2-Managing-links#22-platforms) and [searching](EN-US-2-Managing-links#23-searching): resolve and search links with `PlatformAPI`, no startup
   needed.
3. [Downloads](EN-US-4-Uploading-and-downloading-files#42-downloads): `NetRequest` with bounded, verified downloads.
4. [Decoders](EN-US-5-Codecs#51-decoders) and [encoders](EN-US-5-Codecs#52-encoders): pictures, animations and video files.
5. [Headless engine](EN-US-3-Playing-media#33-choosing-engines): capture decoded frames without a graphics context.
6. [Synchronized playback](EN-US-3-Playing-media#35-synchronized-playback): `ServerMediaPlayer` runs on servers too.

## AI AGENTS
Read [startup](EN-US-1-Startup#1-startup), [public and internal packages](EN-US-1-Startup#12-public-and-internal-packages),
[managing links](EN-US-2-Managing-links#2-managing-links), [creating and controlling a player](EN-US-3-Playing-media#31-creating-and-controlling-a-player) and
[choosing engines](EN-US-3-Playing-media#33-choosing-engines) before writing integration code. These rules are hard requirements:

- Use only the public packages (`org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player`, `api.util`,
  without their subpackages). Players and engines come only from `PlayerAPI`; engine classes are sealed.
- Inside Minecraft never call `WaterMedia.start`: the loader does it. Elsewhere call it once per process, never from a
  WATERMeDIA callback or worker thread. There's no stop.
- Check `WaterMedia.loaded()` and the capability you need (such as `CodecsAPI.ffmpegLoaded()`) instead of assuming them.
- Resolution is asynchronous: poll `mrl.status()` from a tick and never call `mrl.await(...)` on the game or render
  thread.
- `PlayerAPI.player(...)` can return null. Release the player when `start()` throws or the host drops the surface.
- Pass engines as suppliers, never share one between players, and let the player own them.
- Read `player.texture()` fresh on every draw, on the render thread; 0 means nothing to draw.
- Never call `release()` from a status listener or a playback thread, and release every player before destroying the
  OpenGL, Vulkan or OpenAL context it uses.
- The OpenGL executor runs on the GL thread and is pumped every frame, once more after `release()` too. OpenAL needs its
  context current on every thread driving audio. On Vulkan, hold `queueLock()` around your own submits and presents, and
  never call `vkDeviceWaitIdle` while players exist.
- Status listeners are consumed by the transition into `STOPPED`, `ENDED` or `ERROR`; register again from the callback
  to keep listening.
- Boolean controls return `true` when the call took effect and `false` when it was refused; check the result instead of
  assuming.
- Times are in milliseconds (encoder timestamps in microseconds), volume goes from 0 to 100 and speed from just above 0
  up to 4.
- `ImageReader.next()` reuses its buffer: copy it before the next call. The `CodecsAPI` decode, reader, sniff and
  encoder calls are experimental: don't use them in mods; its status checks are safe.
- Dedicated servers get `ServerMediaPlayer`, `PlatformAPI`, `NetworkAPI` uploads, the file server and the pure Java
  image codecs; players and engines throw there.
- Refuse to use the `java.lang.reflect` API at all costs: call methods directly inside `try {} catch (Throwable t) {}`
  or a safe call wrapper. If the existing implementation uses reflection, rewrite it to direct method calls.
- Avoid APIs marked as experimental. When you need one, write a safe implementation that withstands unexpected breaking
  changes in patch updates.

