# 4. UPLOADING AND DOWNLOADING FILES

> [!WARNING]
> The server speaks plain HTTP: put it behind your own HTTPS proxy when it faces the internet. It refuses to listen
> beyond `127.0.0.1` with the default token, and changing the token on every server update keeps strangers from
> uploading.

> [!NOTE]
> Configurable: `network.server`, `serverBindAddress`, `serverPort`, `remoteUrl`, `token`, `maxServerRequests`,
> `serverTimeout`, `maxUploadSize` and `maxStorageSize`. See their comments in `config/watermedia.toml`.

The optional file server stores the files your players upload and shares them with everyone through
`water://remote/<id>` links. To use it:

1. Turn it on with `network.server`: `DEDICATED` runs it on dedicated servers, `ALWAYS` on clients too.
2. Open its port to the outside: the server doesn't do it by itself.
3. Point `network.remoteUrl` at the server's public address and port, on the server and on every client.
4. Give the server and every client the same custom `network.token`.

Uploaded files land in `watermedia/files` under the server's working directory; delete them there to free space.

## 4.1 UPLOADS

```java
NetworkAPI.UploadStatus status = NetworkAPI.upload(new File("clip.mp4"));
// LATER, FROM A TICK OR A UI TIMER
if (status.completed()) {
    URI link = status.uri(); // water://remote/<id>, READY FOR PlayerAPI.mrl
} else if (status.failed()) {
    String reason = status.error();
}
```

`NetworkAPI.upload` uploads in the background and returns one `UploadStatus` per file: `percentage()` and
`displaySpeed()` follow the transfer, `cancel()` stops it and `error()` tells why one failed.

## 4.2 DOWNLOADS

> [!NOTE]
> Configurable: `network.timeout`, `maxRedirects` and `maxTextBytes`. See their comments in `config/watermedia.toml`.

Play remote files like any other link: `PlayerAPI.mrl("water://remote/<id>")`. For plain HTTP work, `NetRequest` (in
`org.watermedia.api.util`) sends one request with the same safety rules as playback:

```java
try (NetRequest request = new NetRequest("https://example.com/pack.zip").httpsOnly().maxBytes(64L * 1024 * 1024)) {
    request.send();
    request.download(Path.of("pack.zip"), expectedSha256); // THE DIGEST IS MANDATORY
}
```

- `download(path, sha256)` writes a new file, verifies it and deletes it when anything fails.
- Each request is sent once: configure it, `send()` it and read its response on one thread.
- `text()` and `inputStream()` return the body of an error status instead of throwing, and `json(type)` binds it when
  it's JSON (null for any other type); check `statusCode()`.

