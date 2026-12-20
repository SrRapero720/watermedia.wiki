# 2. 管理链接
> [!NOTE]
> 可配置项：`platforms.allowMatureContent`、`searchLimit`、`searchCleanupInterval`、`biliBiliCookie`、
> `player.mrlCleanupInterval`、`player.whitelist.*` 和 `player.blacklist.*`。请查看 `config/watermedia.toml`
> 中它们的注释。

MRL（Multimedia Resource Location，多媒体资源位置）会把任何链接变成它所包含的媒体：一个或多个媒体源，
每个源都带有自己的画质、音轨和元数据。它在后台解析，并保留在缓存中。

## 2.1 解析链接
```java
MRL mrl = PlayerAPI.mrl("https://example.com/movie.mp4");    // A WEB LINK, A FILE UNDER THE WORKING DIRECTORY OR A water:// LINK
MRL[] queue = PlayerAPI.preload(firstUri, secondUri);        // START RESOLVING SEVERAL AT ONCE

// FROM A GAME TICK OR A UI TIMER
switch (mrl.status()) {
    case FETCHING -> { }                                     // STILL RESOLVING
    case LOADED -> play(mrl);                                // READY TO PLAY
    case BLOCKED -> showBlocked(mrl.exception());            // MATURE CONTENT OR A SITE THE LISTS REFUSE
    case ERROR -> showError(mrl.exception());                // WHY IT FAILED; A MALFORMED LINK STARTS HERE
    case EXPIRED, FORGOTTEN -> mrl = mrl.reload();           // STALE OR EVICTED: KEEP THE HANDLE reload() RETURNS
}

mrl.subscribe(done -> refreshUi());                          // OR GET CALLED ONCE WHEN IT FINISHES OR FAILS
boolean finished = mrl.await(5_000);                         // OR WAIT, BUT NEVER ON THE GAME OR RENDER THREAD
```

```java
// ONE LINK CAN HOLD SEVERAL SOURCES, SUCH AS A GALLERY WITH AN IMAGE AT 0 AND A VIDEO AT 1
MRL.Source first = mrl.source(0);                            // null FOR A WRONG INDEX
MRL.Source video = mrl.sourceByType(MediaType.VIDEO);        // THE FIRST VIDEO, OR null
List<MRL.Source> all = mrl.sources();

MediaType type = video.type();                               // IMAGE, VIDEO, AUDIO...
Metadata info = video.metadata();                            // TITLE, DESCRIPTION, AUTHOR, DURATION...
URI thumbnail = video.thumbnail();
URI link = video.uri(MediaQuality.HIGH);                     // THE CLOSEST QUALITY AVAILABLE
List<Track> dubs = video.audioTracks();                      // SEPARATE AUDIO TRACKS, THE ORIGINAL FIRST

MediaPlayer player = PlayerAPI.player(mrl, 1, gfx, sfx);     // PLAY THE SOURCE AT INDEX 1 (SEE PLAYING MEDIA)
```

当服务器返回错误状态或非媒体响应时，直链会解析失败；HLS 播放列表会作为一个视频打开，IPTV
播放列表则每个频道对应一个媒体源。

`BLOCKED` 状态的链接会通过 `mrl.exception()` 说明原因：成人内容未被允许时是 `MatureContentException`，
白名单不允许的网站是 `WhitelistException`，黑名单禁止的网站是 `BlacklistException`。黑白名单只检查你写下的链接本身，
而且在任何平台或请求接触它之前就完成检查，因此平台实际传输媒体所用的服务器永远不会被检查，`water://global`
链接也总能通过。

## 2.2 平台
以下平台的链接开箱即可解析：

- 📺 YouTube、Twitch、Kick、BiliBili、Odysee、D.tube、VidLii
- 🐦 Twitter（X）、Bluesky、TikTok、Facebook、Instagram
- 🎵 SoundCloud、Newgrounds（影片、音乐和美术作品）
- 🖼️ Imgur、Lightshot、Medal、Streamable、Sendvid
- 📁 Google Drive、Dropbox、MediaFire
- 🔞 PornHub（仅在开启 `platforms.allowMatureContent` 时）
- 🔗 任何视频、音乐、图片或播放列表的直链，本地文件，以及 [`water://` 链接](#24-water-协议)

YouTube、SoundCloud、Facebook 和 Instagram 通过 _yt-dlp_ 播放，因此需要 Binaries。BiliBili 最高播放 480p；如果在
`platforms.biliBiliCookie` 中填入你的会话 Cookie，最高可达 1080p（VIP 可达 8K）。

```java
Platform.Resolution resolved = PlatformAPI.fetch(uri);       // THE RESOLUTION WITHOUT AN MRL, FOR TOOLS; null WHEN NO PLATFORM HANDLES THE LINK

// YOUR OWN SITE: CHECKED BEFORE THE BUILT-IN PLATFORMS, AND IT NEEDS NO STARTUP
PlatformAPI.register(new Platform() {
    @Override
    public String name() { return "MySite"; }

    @Override
    public Platform.Resolution resolve(final URI uri) throws PlatformException {
        if (!"mysite.com".equals(uri.getHost())) return null;            // NOT YOURS: THE NEXT PLATFORM TRIES
        if (isProfile(uri)) throw PlatformException.unsupported(this.name(), uri); // YOURS BUT NOTHING TO PLAY: MRL GOES ERROR
        if (isMature(uri)) throw new MatureContentException(this.name(), "Mature video"); // MRL GOES BLOCKED

        final Platform.Quality quality = new Platform.Quality(findVideo(uri), 1920, 1080); // REAL SIZE, 0 WHEN UNKNOWN
        final Platform.Source source = new Platform.Source(MediaType.VIDEO, null, null, null, List.of(quality), null, null);
        return new Platform.Resolution(null, source);                    // null EXPIRY: THE LINKS NEVER EXPIRE
    }
});
```

你的平台发生的其他任何失败同样是 `PlatformException`；相册或播放列表会跳过出错的条目，而不是整体失败。

## 2.3 搜索
YouTube（需要 Binaries）、Twitch、Kick 和 Imgur 支持按关键词搜索，你的平台只要重写 `search(query, limit)` 就能加入它们。

```java
List<PlatformResult> results = PlatformAPI.search("lofi");   // RETURNS AT ONCE; THE LIST FILLS AS PLATFORMS ANSWER
boolean searching = PlatformAPI.searching("lofi");           // false ONCE EVERY PLATFORM ANSWERED; POLL BOTH FROM THE UI
for (final PlatformResult hit: results) {
    show(hit.title(), hit.thumbnail(), hit.platform().name()); // WHEN PICKED, PlayerAPI.mrl(hit.uri()) OPENS IT LIKE ANY LINK
}
List<PlatformResult> fresh = PlatformAPI.search("lofi", true); // ASK THE PLATFORMS AGAIN INSTEAD OF THE CACHE
```

新的查询会替换上一个查询；用户还在输入时，它会稍等片刻，等待下一次按键。Twitch 和 Kick 只列出正在直播的频道。

## 2.4 WATER 协议
```java
PlayerAPI.mrl("water://local/config/song.mp3");              // ./config/song.mp3, RESOLVED AGAINST THE WORKING DIRECTORY
PlayerAPI.mrl("water://remote/xyz12345");                    // A FILE ON YOUR FILE SERVER (SEE UPLOADING AND DOWNLOADING FILES)
PlayerAPI.mrl("water://global/abcd6789");                    // A FILE ON OUR GLOBAL SERVER
```

远程（remote）和全局（global）链接携带的是服务器分配的文件 ID，而不是文件夹路径。

## 2.5 HTTPS 信任与凭据
对于 Java 已经信任的证书，HTTPS 都开箱即用，而且这项校验永远不会关闭。

使用自签名证书或你自己的证书颁发机构？把它导入一个信任库，并在 WATERMeDIA 启动之前让 Java 指向它（在 Minecraft
上，把同样的 `-D` 选项放进启动器的 JVM 参数）：

```shell
keytool -importcert -alias my-server -file my-server.crt -keystore my-truststore.jks -storepass changeit -noprompt
java -Djavax.net.ssl.trustStore=my-truststore.jks -Djavax.net.ssl.trustStorePassword=changeit -jar my-app.jar
```

- 空的或损坏的信任库会导致 _FFmpeg_ 无法启动，所以在修复之前视频都不可用。
- 自定义的 _FFmpeg_ 构建可能用它自己的证书而不是 Java 的证书来校验 HTTPS（_Schannel_ 构建信任 Windows
  证书存储）。没有 WATERMeDIA 网络补丁时，它会拒绝需要 Cookie 或登录的链接，因为它可能把这些信息发给其他服务器。
- 登录用的请求头和
  Cookie（`Authorization`、`Cookie`、`X-WaterMedia-Token`）绝不会跟随重定向发给其他服务器，而且重定向只会指向 http 或
  https 链接。
