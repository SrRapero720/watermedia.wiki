# 2. GERENCIAMENTO DE LINKS
> [!NOTE]
> Configurável: `platforms.allowMatureContent`, `searchLimit`, `searchCleanupInterval`, `biliBiliCookie`,
> `player.mrlCleanupInterval`, `player.whitelist.*` e `player.blacklist.*`. Veja os comentários deles em
> `config/watermedia.toml`.

Um MRL (Multimedia Resource Location) transforma qualquer link na mídia que ele contém: uma ou mais fontes, cada uma com
as suas qualidades, faixas de áudio e metadados. Ele é resolvido em segundo plano e fica em cache.

## 2.1 RESOLUÇÃO DE LINKS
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

Um link direto falha quando o servidor responde com um status de erro ou com algo que não é mídia; playlists HLS abrem
como um único vídeo e playlists IPTV como uma fonte por canal.

Um link `BLOCKED` diz o motivo em `mrl.exception()`: uma `MatureContentException` para conteúdo adulto enquanto ele não
está liberado, uma `WhitelistException` para um site que a whitelist não permite, ou uma `BlacklistException` para um
site que a blacklist proíbe. As listas de sites leem só o link do jeito que você o escreveu, antes que qualquer
plataforma ou requisição toque nele, então os servidores de onde uma plataforma transmite nunca são verificados, e os
links `water://global` sempre passam.

## 2.2 PLATAFORMAS
Os links destas plataformas são resolvidos logo de cara:

- 📺 YouTube, Twitch, Kick, BiliBili, Odysee, D.tube, VidLii
- 🐦 Twitter (X), Bluesky, TikTok, Facebook, Instagram
- 🎵 SoundCloud, Newgrounds (filmes, música e arte)
- 🖼️ Imgur, Lightshot, Medal, Streamable, Sendvid
- 📁 Google Drive, Dropbox, MediaFire
- 🔞 PornHub (só com `platforms.allowMatureContent` ativado)
- 🔗 Links diretos para qualquer vídeo, música, imagem ou playlist, arquivos locais e
  [links `water://`](#24-o-protocolo-water)

YouTube, SoundCloud, Facebook e Instagram tocam pelo _yt-dlp_, que exige o Binaries. O BiliBili toca até 480p, ou até
1080p (8K com VIP) com o seu cookie de sessão em `platforms.biliBiliCookie`.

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

Qualquer outra falha da sua plataforma também é uma `PlatformException`, e um álbum ou playlist pula um item com
problema em vez de falhar inteiro.

## 2.3 BUSCA
YouTube (com o Binaries), Twitch, Kick e Imgur buscam por palavra-chave, e a sua plataforma entra no grupo
sobrescrevendo `search(query, limit)`.

```java
List<PlatformResult> results = PlatformAPI.search("lofi");   // RETURNS AT ONCE; THE LIST FILLS AS PLATFORMS ANSWER
boolean searching = PlatformAPI.searching("lofi");           // false ONCE EVERY PLATFORM ANSWERED; POLL BOTH FROM THE UI
for (final PlatformResult hit: results) {
    show(hit.title(), hit.thumbnail(), hit.platform().name()); // WHEN PICKED, PlayerAPI.mrl(hit.uri()) OPENS IT LIKE ANY LINK
}
List<PlatformResult> fresh = PlatformAPI.search("lofi", true); // ASK THE PLATFORMS AGAIN INSTEAD OF THE CACHE
```

Uma nova consulta substitui a anterior, e enquanto o usuário continua digitando ela espera um instante pela próxima
tecla. Twitch e Kick só listam canais ao vivo.

## 2.4 O PROTOCOLO WATER
```java
PlayerAPI.mrl("water://local/config/song.mp3");              // ./config/song.mp3, RESOLVED AGAINST THE WORKING DIRECTORY
PlayerAPI.mrl("water://remote/xyz12345");                    // A FILE ON YOUR FILE SERVER (SEE UPLOADING AND DOWNLOADING FILES)
PlayerAPI.mrl("water://global/abcd6789");                    // A FILE ON OUR GLOBAL SERVER
```

Os links remote e global carregam o ID de arquivo que o servidor deu, não um caminho de pasta.

## 2.5 CONFIANÇA HTTPS E CREDENCIAIS
O HTTPS funciona de cara com os certificados em que o Java já confia, e essa verificação nunca é desligada.

Vai usar um certificado autoassinado ou a sua própria autoridade? Importe-o num truststore e aponte o Java para ele
antes de o WATERMeDIA iniciar (no Minecraft, coloque as mesmas opções `-D` nos argumentos da JVM do launcher):

```shell
keytool -importcert -alias my-server -file my-server.crt -keystore my-truststore.jks -storepass changeit -noprompt
java -Djavax.net.ssl.trustStore=my-truststore.jks -Djavax.net.ssl.trustStorePassword=changeit -jar my-app.jar
```

- Um truststore vazio ou quebrado impede o _FFmpeg_ de iniciar, então o vídeo fica desligado até ele ser corrigido.
- Uma build personalizada do _FFmpeg_ pode verificar o HTTPS com os próprios certificados em vez dos do Java (uma build
  com _Schannel_ confia no repositório do Windows). Sem os patches de rede do WATERMeDIA, ela recusa links que pedem
  cookies ou login, já que poderia enviá-los para outro servidor.
- Os headers de login e os cookies (`Authorization`, `Cookie`, `X-WaterMedia-Token`) nunca seguem um redirecionamento
  para outro servidor, e os redirecionamentos só vão para links http ou https.
