# 🦆 简介
WATERMeDIA 是一个提供多媒体 API 的库，可以播放、解码、编码和处理视频、音频与图片。如果你用过 _ExoPlayer_ 或
_VLCJ_，会觉得很熟悉，不过这里的一切都已准备就绪：你永远不用和缓冲区、平面、字节序或步长打交道。

它会解析媒体链接（YouTube、Twitch、直链文件等等），完成解码，再把画面帧交给你的图形引擎（OpenGL、Vulkan、AWT、JavaFX），
把声音交给你的音频引擎（OpenAL、Java Sound）。图片和动画由我们自己的纯 Java 解码器处理；视频和音频则交给 _FFmpeg_，
它打包在配套模组 _WATERMeDIA: Binaries_ 中。需要 Java 17 或更高版本。

本指南中的每个示例都是集成代码片段：`renderThread`、`renderExecutor` 或 `mrl` 这类变量来自你自己的代码。

# 🪁 版本规则
> [!IMPORTANT]
> 本规则不适用于实验性 API 或内部代码

每个数字都会告诉你改了什么，以及是否可能造成破坏。

**版本号递增规则**
``X.Y.Z-<channel>.W``
- ``X``：完全重写，你对这个库了解的一切都被推翻，并从零重新构建
- ``Y``：破坏性变更，即可能或一定会破坏你现有实现的重构、重命名和 API 移除
- ``Z``：热修复、补丁、改进、新 API 和弃用注解，不含任何破坏性变更。
- ``<channel>``：ALPHA 或 BETA 渠道，正式版不使用这个版本后缀
  - 注意：有时会故意省略它，因为有些模组加载器遇到它会弄坏版本范围。
- ``W``：ALPHA 或 BETA 的发布序号，在正式版渠道上省略

这是一项**保证：``Z`` 升级绝不会提交任何破坏性变更**，所以你可以放心地按 ``[3.0.1,3.1)`` 的范围依赖 watermedia

# 🗺 索引
选择与你要构建的东西相符的路线。

## MINECRAFT：添加视频的模组开发者
1. [环境准备](ZH-CN-0-Setup#0-环境准备)：添加依赖并遵守版本范围。
2. [软件限制](ZH-CN-1-Startup#11-软件限制)：支持的 Minecraft 和加载器版本。
3. [管理链接](ZH-CN-2-Managing-links#2-管理链接)：把链接变成媒体源。
4. [创建与控制播放器](ZH-CN-3-Playing-media#31-创建与控制播放器)。
5. [选择引擎](ZH-CN-3-Playing-media#33-选择引擎)：在游戏自己的上下文上使用 OpenGL、Vulkan 和 OpenAL。
6. [空间音频](ZH-CN-3-Playing-media#34-空间音频)：带位置的屏幕、立体声对和扬声器。
7. [同步播放](ZH-CN-3-Playing-media#35-同步播放)：每位玩家看到的都是同一时刻。
8. [上传与下载文件](ZH-CN-4-Uploading-and-downloading-files#4-上传与下载文件)：通过文件服务器分享文件。

## 桌面应用
1. [环境准备](ZH-CN-0-Setup#0-环境准备)：Gradle 依赖、运行时库和[配置](ZH-CN-0-Setup#02-配置)。
2. [启动](ZH-CN-1-Startup#1-启动)：只启动一次 WATERMeDIA，并显示加载界面。
3. [管理链接](ZH-CN-2-Managing-links#2-管理链接)与[搜索](ZH-CN-2-Managing-links#23-搜索)。
4. [创建与控制播放器](ZH-CN-3-Playing-media#31-创建与控制播放器)以及[音轨](ZH-CN-3-Playing-media#32-音轨与语言)。
5. [选择引擎](ZH-CN-3-Playing-media#33-选择引擎)：AWT、JavaFX、OpenGL 或 Vulkan，再加上 OpenAL 或 Java Sound。
6. [诊断与示例](ZH-CN-1-Startup#13-诊断与示例)。

## 代码工具
无需窗口即可运行的命令行工具、机器人、转换器和服务。

1. [环境准备](ZH-CN-0-Setup#0-环境准备)与[启动](ZH-CN-1-Startup#1-启动)：哪些需要启动，哪些不需要。
2. [平台](ZH-CN-2-Managing-links#22-平台)与[搜索](ZH-CN-2-Managing-links#23-搜索)：用 `PlatformAPI` 解析和搜索链接，无需启动。
3. [下载](ZH-CN-4-Uploading-and-downloading-files#42-下载)：使用 `NetRequest` 进行有大小上限且经过校验的下载。
4. [解码器](ZH-CN-5-Codecs#51-解码器)与[编码器](ZH-CN-5-Codecs#52-编码器)：图片、动画和视频文件。
5. [无头引擎](ZH-CN-3-Playing-media#33-选择引擎)：无需图形上下文即可捕获解码后的帧。
6. [同步播放](ZH-CN-3-Playing-media#35-同步播放)：`ServerMediaPlayer` 在服务器上也能运行。

## AI 智能体
编写集成代码之前，请先阅读[启动](ZH-CN-1-Startup#1-启动)、[公开包与内部包](ZH-CN-1-Startup#12-公开包与内部包)、[管理链接](ZH-CN-2-Managing-links#2-管理链接)、
[创建与控制播放器](ZH-CN-3-Playing-media#31-创建与控制播放器)和[选择引擎](ZH-CN-3-Playing-media#33-选择引擎)。以下规则是硬性要求：

- 只使用公开包（`org.watermedia`、`api.codecs`、`api.network`、`api.platform`、`api.player`、`api.util`，
  不含它们的子包）。播放器和引擎只能从 `PlayerAPI` 获取；引擎类都是密封类（sealed）。
- 在 Minecraft 中绝不要调用 `WaterMedia.start`：加载器会替你调用。在其他环境中，每个进程只调用一次，并且绝不要在
  WATERMeDIA 的回调或工作线程中调用。不存在停止操作。
- 检查 `WaterMedia.loaded()` 以及你需要的能力（例如 `CodecsAPI.ffmpegLoaded()`），不要想当然地认为它们可用。
- 解析是异步的：在 tick 中轮询 `mrl.status()`，绝不要在游戏线程或渲染线程上调用 `mrl.await(...)`。
- `PlayerAPI.player(...)` 可能返回 null。当 `start()` 抛出异常或宿主丢弃绘制表面时，释放播放器。
- 以 supplier 的形式传入引擎，绝不要在多个播放器之间共享同一个引擎，并让播放器持有它们。
- 每次绘制时都在渲染线程上重新读取 `player.texture()`；0 表示没有可绘制的内容。
- 绝不要在状态监听器或播放线程中调用 `release()`；在销毁播放器所用的 OpenGL、Vulkan 或 OpenAL
  上下文之前，先释放每个播放器。
- OpenGL 执行器运行在 GL 线程上，每帧都要驱动（pump）它，`release()` 之后也要再驱动一次。OpenAL
  要求每个驱动音频的线程都把它的上下文设为当前上下文。在 Vulkan 上，你自己的提交（submit）和呈现（present）要用
  `queueLock()` 包住，并且只要还有播放器存在，就绝不要调用 `vkDeviceWaitIdle`。
- 状态监听器会在状态转入 `STOPPED`、`ENDED` 或 `ERROR` 时被消耗掉；想继续监听，就在回调中重新注册。
- 布尔型控制方法在调用生效时返回 `true`，被拒绝时返回 `false`；请检查返回值，不要想当然。
- 时间以毫秒为单位（编码器时间戳以微秒为单位），音量范围是 0 到 100，速度范围是略大于 0 到 4。
- `ImageReader.next()` 会复用它的缓冲区：在下一次调用前先复制一份。`CodecsAPI` 的 decode、reader、sniff 和 encoder
  调用是实验性的：不要在模组中使用；它的状态检查方法可以放心使用。
- 专用服务器上可用的有 `ServerMediaPlayer`、`PlatformAPI`、`NetworkAPI` 上传、文件服务器和纯 Java
  图片编解码器；在那里使用播放器和引擎会抛出异常。
- 无论如何都要拒绝使用 `java.lang.reflect` API：改为在 `try {} catch (Throwable t) {}`
  或安全调用包装器中直接调用方法。如果现有实现使用了反射，请把它改写为直接的方法调用。
- 尽量避免使用标记为实验性的 API。确实需要时，请编写安全的实现，以应对补丁更新中意外出现的破坏性变更。
