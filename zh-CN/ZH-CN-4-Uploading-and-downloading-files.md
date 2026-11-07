# 4. 上传与下载文件
> [!WARNING]
> 服务器使用的是明文 HTTP：面向互联网时，请把它放在 HTTPS 代理后面。使用默认令牌时，它拒绝在 `127.0.0.1`
> 以外的地址上启动：请设置你自己的令牌，并在每次更新服务器时更换它，这样陌生人就无法上传文件。

> [!NOTE]
> 可配置项：`network.server`、`serverBindAddress`、`serverPort`、`remoteUrl`、`token`、`maxServerRequests`、
> `serverTimeout`、`maxUploadSize` 和 `maxStorageSize`。请查看 `config/watermedia.toml` 中它们的注释。

可选的文件服务器会存储你的玩家上传的文件，并通过 `water://remote/<id>` 链接分享给所有人。使用方法：

1. 用 `network.server` 开启它：`DEDICATED` 让它在专用服务器上运行，`ALWAYS` 则在客户端上也运行。
2. 向外部开放它的端口：服务器不会自己去做。
3. 在服务器和每个客户端上，把 `network.remoteUrl` 指向服务器的公网地址和端口。
4. 给服务器和每个客户端设置相同的自定义 `network.token`。

上传的文件存放在服务器工作目录下的 `watermedia/files` 中；在那里删除它们即可释放空间。

## 4.1 上传
```java
NetworkAPI.UploadStatus status = NetworkAPI.upload(new File("clip.mp4"));
// LATER, FROM A TICK OR A UI TIMER
if (status.completed()) {
    URI link = status.uri(); // water://remote/<id>, READY FOR PlayerAPI.mrl
} else if (status.failed()) {
    String reason = status.error();
}
```

`NetworkAPI.upload` 在后台上传，并为每个文件返回一个 `UploadStatus`：`percentage()` 和 `displaySpeed()`
跟踪传输进度，`cancel()` 停止传输，`error()` 说明失败的原因。

## 4.2 下载
> [!NOTE]
> 可配置项：`network.timeout`、`maxRedirects` 和 `maxTextBytes`。请查看 `config/watermedia.toml` 中它们的注释。

像播放其他任何链接一样播放远程文件：`PlayerAPI.mrl("water://remote/<id>")`。对于普通的 HTTP 工作，`NetRequest`（位于
`org.watermedia.api.util`）会以与播放相同的安全规则发送一个请求：

```java
try (NetRequest request = new NetRequest("https://example.com/pack.zip").httpsOnly().maxBytes(64L * 1024 * 1024)) {
    request.send();
    request.download(Path.of("pack.zip"), expectedSha256); // THE DIGEST IS MANDATORY
}
```

- `download(path, sha256)` 会写入一个新文件并校验它，任何环节失败时都会删除该文件。
- 每个请求只发送一次：在同一个线程上配置它、调用 `send()` 并读取响应。
- 遇到错误状态时，`text()` 和 `inputStream()` 会返回响应体而不是抛出异常，`json(type)` 在响应体是 JSON
  时会绑定它（其他类型则返回 null）；请检查 `statusCode()`。
