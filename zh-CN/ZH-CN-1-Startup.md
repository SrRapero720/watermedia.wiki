# 1. 启动

在 Forge、NeoForge 和 Fabric 这类原生支持的主流模组加载器上，加载器会替你启动 WATERMeDIA：你不需要按本节操作。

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

因此有 Binaries 时 `steps()` 为 5，没有时为 4；`loading()`、`step()` 和 `steps()`
可以在任何线程上安全轮询，用于加载界面。

- `start` 会在进程生命周期内把每个模块加载一次。任何东西都不会卸载：没有停止操作，第二次调用 `start`
  会抛出异常，失败的启动也无法在同一进程中重试。
- 临时目录传 null 时会变成 `<java.io.tmpdir>/watermedia`，工作目录传 null
  时则使用当前目录。最后一个参数选择客户端环境；仅限客户端的模块（Binaries、编解码器、播放器）在专用服务器上会跳过启动。
- 可选部分（文件服务器、_FFmpeg_）失败时会记录日志并保持关闭，加载过程照常完成，所以请检查你需要的能力，例如
  `CodecsAPI.ffmpegLoaded()`。
- 其他任何失败（配置、已安装的 Binaries 模块）都会让 `start` 抛出
  `IllegalStateException`，并以该失败作为异常原因，`loaded()` 保持为 false。
- `start` 拒绝在 WATERMeDIA 的工作线程上运行，所以绝不要在它的回调中调用。

每个 API 自己知道它的模块是否已加载：

- 在播放器模块启动之前，`PlayerAPI.mrl` 和 `PlayerAPI.player` 返回的播放器都会抛出
  `IllegalStateException`，在专用服务器上则始终如此。
- 在网络模块启动之前，`NetworkAPI.upload`
  会抛出异常。它还会立即拒绝任何不是现有文件的输入；而远程服务器无法访问或配置错误时，则是返回的状态变为失败。
- `PlatformAPI` 无需启动：它的注册表是静态的，`register`、`fetch` 和 `search` 随时可用。需要 Binaries
  的处理器（YouTube、_yt-dlp_）在它加载之前会以它们自己的 `PlatformException` 失败，在专用服务器上则始终失败；没有
  Binaries JAR 时它们根本不存在，所以 `fetch` 对它们的链接返回 null。
- 通过 `CodecsAPI` 进行的纯 Java 图片解码、`ServerMediaPlayer`、`MathUtil` 和 `MathEases` 完全不需要启动。

播放器持有由你传给 `PlayerAPI.player` 的 supplier 所创建的引擎。请通过 supplier 延迟创建引擎，
这样不可用的媒体源就不会泄漏预先分配的原生资源。你的应用持有它自己的 OpenGL、Vulkan 和 OpenAL 上下文：
在销毁这些上下文之前，先在正确的宿主上下文上释放每个播放器；设备或上下文重新加载之后，要创建新的引擎。
原生库永远不会卸载，也无法在运行中的 JVM 内切换版本。

## 1.1 软件限制

### 被屏蔽的启动器

当游戏由 _TLauncher_ 启动时，Minecraft 引导程序会拒绝启动。它们通过它注入的皮肤模组、类、类路径上的文件、JVM
选项、线程和父进程来识别它，并在失败时指明证据；游戏目录或用户目录中旧安装的残留只会记录一条警告。嵌入 WATERMeDIA
的应用会跳过这项检查。

### 兼容版本

Forge、NeoForge 和 Fabric 会在客户端和专用服务器上加载 WATERMeDIA，并拒绝此列表之外的 Minecraft 版本：

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 或更新的 40.x | ⛔ | 0.14 或更新的 0.x |
| 1.19.2 | 43.5.0 或更新的 43.x | ⛔ | 0.14 或更新的 0.x |
| 1.20.1 | 47.4.2 或更新的 47.x | ⛔ | 0.14 或更新的 0.x |
| 1.21.1 | 52.1.1 或更新的 52.x | 21.1.0 或更新的 21.1.x | 0.14 或更新的 0.x |
| 1.21.11 | 61.0.5 或更新的 61.x | 21.11.0 或更新的 21.11.x | 0.14 或更新的 0.x |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 或更新的 0.x |
| 26.2 | 65.x | 26.2.0.x | 0.14 或更新的 0.x |

- 在 Minecraft 上，接受 Java 17 到 25。
- WATERMeDIA 与 Binaries 互相接受的版本范围是 3.0.0 到 3.1.0（不含 3.1.0）；更早的 3.0.0 BETA 构建会被拒绝。
- Fabric 无法把依赖限定为仅客户端，所以它的引导程序会在客户端上要求 Binaries，它的清单文件也会拒绝不兼容的 Binaries
  版本。

## 1.2 公开包与内部包

公开 API 由以下包组成：`org.watermedia`、`api.codecs`、`api.network`、`api.platform`、`api.player` 和 `api.util`，
不含它们的子包。其余一切都是内部的：编解码器的读取器、编码器和数据块结构，播放器的队列和缓存，内置平台，引导程序，
`org.watermedia.tools` 以及内置的 _FFmpeg_ 绑定。Binaries 也使用 `org.watermedia.tools` 中的摘要、文件和 JSON 工具。

这个 JAR 没有声明 Java 模块，所以没有任何加载器会屏蔽内部包；尽管如此，请把这条边界当作约定，使用
`PlayerAPI.player`、`PlatformAPI.fetch` 这类公开入口，而不是它们背后的内部类。贡献者可以在项目根目录运行
`gradle javadocInventory`，列出缺少文档的公开方法及其文件名和行号；它只做报告，并且只检查 `gradle.properties` 的
`public_packages` 中列出的公开包。

> [!WARNING]
> `CodecsAPI` 是实验性的：`decode`、`reader`、`sniff` 和 `encoder`，以及它们返回的 `ImageReader`、`Encoder` 和滤镜，
> 可能在任何更新中变化或失效，且不遵循版本规则，所以暂时不要在你的模组中使用它们。媒体播放器已经替你使用了这些编解码器，
> 而状态检查方法（`ffmpegLoaded()`、`ffmpegError()`、`vulkanDecode()`）可以放心调用。

## 1.3 诊断与示例

项目的日志记录器是 `watermedia` 和 `watermedia_binaries`；诊断时把这两个名称设为 DEBUG 级别。

- 项目日志会完整显示媒体链接，让路径和 ID 在调试时依然有用。日志会遮蔽链接中的密码（`user:password@`）、裸露的 JWT
  令牌、`Authorization` 和 `Cookie` 的值、Minecraft 会话参数以及看起来像机密的 `key=value`
  键值对（应用的日志上传也经过同一个过滤器）。携带机密的异常堆栈会以脱敏文本的形式保留它的类型、调用栈、
  原因和被抑制的异常。
- 不会按时间窗口聚合任何日志：可能重复出现的异常情况（帧缓冲区过短、布局被拒绝、回调失败、上传被拒绝）在每个引擎、
  播放器、服务器或缓存中只在第一次出现时记录，之后保持安静；过慢的播放迭代会被计数，并在运行结束时汇报一次。
- _FFmpeg_ 仍会把它自己的原生日志行写到进程的错误输出，不经过项目日志记录器及其脱敏处理；
  通过项目日志记录器转发这些日志的功能已经就绪，但在 macOS 和 Linux 验证完成之前保持禁用。
- `-Dwatermedia.glchecks=true` 会在引擎的上传路径中开启 OpenGL 错误检查。

`src/test/java/org/watermedia/ApiGuideExample.java`
编译了每个图形和音频引擎的工厂用法，以及同步播放的两端：时钟和跟随者。其中的图片解码示例会用 `DownscaleFilter`
过滤每一帧，它在 `ApiGuideExampleTest` 中运行；GUI、音频设备和 Minecraft
相关的行为需要对应的宿主集成。常规的播放和空间音频测试套件会分别覆盖真实的 _FFmpeg_ 和 OpenAL 行为。使用
`-Prequire_natives=true` 启动的测试（CI 的原生任务）在缺少 _FFmpeg_ 原生库时会失败，而不是跳过。
