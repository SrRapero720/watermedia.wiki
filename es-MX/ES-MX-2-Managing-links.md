# 2. MANEJO DE ENLACES
> [!NOTE]
> Configurable: `platforms.allowMatureContent`, `searchLimit`, `searchCleanupInterval`, `biliBiliCookie`,
> `player.mrlCleanupInterval`, `player.whitelist.*` y `player.blacklist.*`. Mira sus comentarios en
> `config/watermedia.toml`.

Un MRL (Multimedia Resource Location) convierte cualquier enlace en el contenido que guarda: una o más fuentes, cada una
con sus calidades, pistas de audio y metadatos. Se resuelve en segundo plano y se queda en caché.

## 2.1 RESOLVER ENLACES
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

Un enlace directo falla cuando el servidor responde con un estado de error o con algo que no es multimedia; las listas
de reproducción HLS se abren como un solo video y las de IPTV como una fuente por canal.

Un enlace `BLOCKED` te dice el motivo con `mrl.exception()`: una `MatureContentException` para contenido maduro mientras
no esté permitido, una `WhitelistException` para un sitio que la lista blanca no admite, o una `BlacklistException` para
un sitio que la lista negra prohíbe. Las listas de sitios sólo leen el enlace tal como lo escribiste, antes de que lo
toque cualquier plataforma o solicitud, así que los servidores desde donde transmite una plataforma nunca se revisan, y
los enlaces `water://global` siempre pasan.

## 2.2 PLATAFORMAS
Los enlaces de estas plataformas se resuelven de fábrica:

- 📺 YouTube, Twitch, Kick, BiliBili, Odysee, D.tube, VidLii
- 🐦 Twitter (X), Bluesky, TikTok, Facebook, Instagram
- 🎵 SoundCloud, Newgrounds (películas, música y arte)
- 🖼️ Imgur, Lightshot, Medal, Streamable, Sendvid
- 📁 Google Drive, Dropbox, MediaFire
- 🔞 PornHub (sólo con `platforms.allowMatureContent` activado)
- 🔗 Enlaces directos a cualquier video, música, imagen o lista de reproducción, archivos locales y
  [enlaces `water://`](#24-el-protocolo-water)

YouTube, SoundCloud, Facebook e Instagram se reproducen con _yt-dlp_, que requiere Binaries. BiliBili se reproduce hasta
480p, o hasta 1080p (8K con VIP) con tu cookie de sesión en `platforms.biliBiliCookie`.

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

Cualquier otra falla de tu plataforma también es una `PlatformException`, y un álbum o una lista de reproducción salta
un elemento malo en lugar de fallar completo.

## 2.3 BÚSQUEDA
YouTube (con Binaries), Twitch, Kick e Imgur buscan por palabra clave, y tu plataforma se une a ellas sobrescribiendo
`search(query, limit)`.

```java
List<PlatformResult> results = PlatformAPI.search("lofi");   // RETURNS AT ONCE; THE LIST FILLS AS PLATFORMS ANSWER
boolean searching = PlatformAPI.searching("lofi");           // false ONCE EVERY PLATFORM ANSWERED; POLL BOTH FROM THE UI
for (final PlatformResult hit: results) {
    show(hit.title(), hit.thumbnail(), hit.platform().name()); // WHEN PICKED, PlayerAPI.mrl(hit.uri()) OPENS IT LIKE ANY LINK
}
List<PlatformResult> fresh = PlatformAPI.search("lofi", true); // ASK THE PLATFORMS AGAIN INSTEAD OF THE CACHE
```

Una búsqueda nueva reemplaza a la anterior, y mientras el usuario sigue escribiendo espera un momento a la siguiente
tecla. Twitch y Kick sólo listan canales en vivo.

## 2.4 EL PROTOCOLO WATER
```java
PlayerAPI.mrl("water://local/config/song.mp3");              // ./config/song.mp3, RESOLVED AGAINST THE WORKING DIRECTORY
PlayerAPI.mrl("water://remote/xyz12345");                    // A FILE ON YOUR FILE SERVER (SEE UPLOADING AND DOWNLOADING FILES)
PlayerAPI.mrl("water://global/abcd6789");                    // A FILE ON OUR GLOBAL SERVER
```

Los enlaces remotos y globales llevan el ID de archivo que dio el servidor, no la ruta de una carpeta.

## 2.5 CONFIANZA HTTPS Y CREDENCIALES
HTTPS funciona de fábrica con los certificados en los que Java ya confía, y esa revisión nunca se apaga.

¿Usas un certificado autofirmado o tu propia autoridad certificadora? Impórtalo en un truststore
y apunta Java hacia él antes de que arranque WATERMeDIA (en Minecraft, pon las mismas opciones `-D` en los argumentos
de JVM del launcher):

```shell
keytool -importcert -alias my-server -file my-server.crt -keystore my-truststore.jks -storepass changeit -noprompt
java -Djavax.net.ssl.trustStore=my-truststore.jks -Djavax.net.ssl.trustStorePassword=changeit -jar my-app.jar
```

- Un truststore vacío o dañado impide que _FFmpeg_ arranque, así que el video se queda apagado hasta que lo arregles.
- Una compilación personalizada de _FFmpeg_ puede revisar HTTPS con sus propios certificados en lugar de los de Java
  (una compilación con _Schannel_ confía en el almacén de Windows). Sin los parches de red de WATERMeDIA rechaza los
  enlaces que piden cookies o un inicio de sesión, ya que podría enviarlos a otro servidor.
- Los encabezados y cookies de inicio de sesión (`Authorization`, `Cookie`, `X-WaterMedia-Token`) nunca siguen una
  redirección hacia otro servidor, y las redirecciones sólo van a enlaces http o https.
