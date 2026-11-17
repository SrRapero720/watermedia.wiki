# 1. 启动
在 Forge、NeoForge 和 Fabric 上，加载器会替你启动 WATERMeDIA：跳过本节即可。

**示例：**
```java
import org.watermedia.WaterMedia;

WaterMedia.start("My application", temporaryDirectory, workingDirectory, true);
boolean ready = WaterMedia.loaded(); // true ONCE EVERY MODULE FINISHED; CHECK THE CAPABILITY YOU NEED TOO
String module = WaterMedia.loading(); // MODULE CURRENTLY LOADING
int step = WaterMedia.step(); // CURRENT LOADING STEP
int steps = WaterMedia.steps(); // TOTAL LOADING STEPS
```

它按以下顺序加载：
- 配置（`watermedia.toml`）
- Binaries（仅当它的 JAR 存在时）
- `NetworkAPI`
- `CodecsAPI`
- `PlayerAPI`

有 Binaries 时 `steps()` 为 5，没有时为 4。你可以在任何线程上读取 `loading()`、`step()` 和 `steps()`，用于加载界面。

- `start` 每个进程只运行一次：没有停止操作，第二次调用 `start` 会抛出异常，失败的启动也无法重试。
- 传 null 时，临时目录为 `<java.io.tmpdir>/watermedia`，工作目录则为当前目录。最后一个参数表示是否为客户端；
  在专用服务器上，Binaries、编解码器和播放器都不会启动。
- 如果某个可选部分（文件服务器、_FFmpeg_）失败，它会保持关闭，加载照常继续：请检查你需要的能力，例如
  `CodecsAPI.ffmpegLoaded()`。
- 其他任何失败（配置、已安装的 Binaries）都会让 `start` 抛出 `IllegalStateException`，并以该失败作为异常原因，`loaded()`
  保持为 false。
- 绝不要在 WATERMeDIA 的线程或回调中调用 `start`：它会拒绝运行。

每个 API 都知道它的模块是否已加载：

- 在播放器启动之前，`PlayerAPI.mrl` 会抛出 `IllegalStateException`，在专用服务器上则始终如此。
- 在网络启动之前，或者传入的不是现有文件时，`NetworkAPI.upload`
  会抛出异常；服务器宕机或配置错误则会体现在它返回的状态中。
- `PlatformAPI` 无需启动：`register`、`fetch` 和 `search` 始终可用。使用 Binaries
  的平台（YouTube、_yt-dlp_）在它加载之前会以 `PlatformException` 失败，在专用服务器上则始终失败；没有 Binaries JAR
  时，`fetch` 对它们的链接返回 null。
- 通过 `CodecsAPI` 进行的纯 Java 图片解码、`ServerMediaPlayer`、`MathUtil` 和 `MathEases` 都不需要启动。

播放器持有你的 supplier 创建的引擎。请传入
supplier，而不是已经构建好的引擎：这样媒体源不存在时，不会留下任何悬空的原生资源。OpenGL、Vulkan 和 OpenAL
上下文归你所有：销毁它们之前先释放每个播放器，重新加载设备或上下文时要创建新的引擎。JVM
运行期间，原生库永远不会卸载，也不会切换版本。

## 1.1 软件限制
### 被屏蔽的启动器
当游戏由 _TLauncher_ 启动时，WATERMeDIA 在 Minecraft
上不会启动，报错信息会说明是哪些特征暴露了它。旧安装的残留只会记录一条警告，嵌入 WATERMeDIA 的应用会跳过这项检查。

### 兼容版本
Forge、NeoForge 和 Fabric 会在以下版本的客户端和专用服务器上加载 WATERMeDIA，并拒绝其他版本：

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 或更新的 40.x | ⛔ | 0.14 或更新的 0.x |
| 1.19.2 | 43.5.0 或更新的 43.x | ⛔ | 0.14 或更新的 0.x |
| 1.20.1 | 47.4.2 或更新的 47.x | ⛔ | 0.14 或更新的 0.x |
| 1.21.1 | 52.1.1 或更新的 52.x | 21.1.0 或更新的 21.1.x | 0.14 或更新的 0.x |
| 1.21.11 | 61.0.5 或更新的 61.x | 21.11.0 或更新的 21.11.x | 0.14 或更新的 0.x |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 或更新的 0.x |
| 26.2 | 65.x | 26.2.0.x | 0.14 或更新的 0.x |
| 26.3 | 66.x | 26.3.0.x | 0.14 或更新的 0.x |

- 在 Minecraft 上，接受 Java 17 到 25。
- WATERMeDIA 与 Binaries 互相接受的版本范围是 3.0.0 到 3.1.0（不含 3.1.0）；旧的 3.0.0 BETA 构建则不行。
- Fabric 无法只在客户端上要求某个依赖，所以在那里由引导程序在客户端上要求 Binaries。

## 1.2 公开包与内部包
公开 API 由以下包组成：`org.watermedia`、`api.codecs`、`api.network`、`api.platform`、`api.player` 和
`api.util`，不含它们的子包。其余一切都是内部的。

没有什么会阻止你访问内部代码，但请使用 `PlayerAPI.player`、`PlatformAPI.fetch`
这类公开入口，不要碰它们背后的东西。如果你参与贡献，`gradle javadocInventory` 会列出缺少文档的公开方法。

> [!WARNING]
> `CodecsAPI` 是实验性的：`decode`、`reader`、`sniff`、`encoder` 以及与它们相关的读取器、
> 编码器和滤镜可能在任何更新中变化，且不遵循版本规则。暂时不要在你的模组中使用它们；播放器已经替你使用了它们。
> 状态检查方法（`ffmpegLoaded()`、`ffmpegError()`、`vulkanDecode()`）可以放心使用。

## 1.3 诊断与示例
项目的日志记录器是 `watermedia` 和 `watermedia_binaries`；诊断时把这两个名称设为 DEBUG 级别。

- 日志会完整显示链接，方便调试，但会隐藏机密：链接中的密码、JWT 令牌、`Authorization`、`Cookie`、Minecraft
  会话，以及任何看起来像机密的 `key=value`。应用的日志上传也经过同一个过滤器。
- 会重复出现的问题（缓冲区过短、布局被拒绝、回调失败、上传被拒绝）在每个引擎、播放器、
  服务器或缓存中只在第一次出现时记录。过慢的迭代会被计数，并在结束时汇报一次。
- _FFmpeg_ 仍会把它自己的日志写到错误输出，不经过项目日志记录器及其机密过滤器。
- 每条异常消息和每行错误日志都带有形如 `(wm_err:0720)` 的代码。每个代码都是一个 `WaterMedia.ERR_*` 常量，对应 WATERMeDIA
  中的一处位置，报告问题时请附上它；应用的 **Upload Logs** 会列出找到的代码。
- `-Dwatermedia.glchecks=true` 会在上传帧时开启 OpenGL 错误检查。

`src/test/java/org/watermedia/ApiGuideExample.java`
包含每个引擎以及同步播放（时钟和跟随者）的可编译示例；其中的图片示例在 `ApiGuideExampleTest`
中运行。如果你参与贡献，`-Prequire_natives=true` 会让测试在缺少 _FFmpeg_ 原生库时失败，而不是跳过。
