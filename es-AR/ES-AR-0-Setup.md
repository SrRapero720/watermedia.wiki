# 0. INSTALACIÓN

En entornos de Minecraft no hace falta nada de acá salvo respetar el rango de versiones del jar: sumá WATERMeDIA como
dependencia de compilación, declarala como dependencia requerida de tu mod dentro de los rangos que figuran en
[restricciones de software](ES-AR-1-Startup#11-restricciones-de-software), y el loader la provee en tiempo de ejecución. Los clientes
también necesitan tener instalado _WATERMeDIA: Binaries_ (mirá [Binaries y FFmpeg](#01-binaries-y-ffmpeg)).

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compileOnly "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.0
}
```

En aplicaciones Java propias o juegos hechos en Java, el entorno tiene que proveer:

```gradle
repositories {
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.SrRapero720:watermedia:$watermedia_version"
    implementation "com.github.SrRapero720:watermedia-binaries:$binaries_version" // FFMPEG, YT-DLP AND BOTGUARD, OPTIONAL
    implementation "com.github.SrRapero720:waterconfig:1.0.0.1" // MIN WATERCONFIG VERSION
    implementation "com.google.code.gson:gson:2.10" // MIN GSON VERSION
    implementation "org.apache.logging.log4j:log4j-api:2.26.1" // MIN LOG4J VERSION, PLUS THE BACKEND YOUR APP LOGS WITH
    implementation "org.joml:joml:1.10.8" // MIN JOML VERSION
    // LWJGL 3.3.6 MODULES, ONLY FOR THE ENGINES YOU USE (SEE THE TABLE BELOW)
}
```

| Motor | Librerías extra en tiempo de ejecución |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` y `lwjgl-opengl`, con sus nativos |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` y `lwjgl-shaderc` (los shaders se compilan en tiempo de ejecución), con sus nativos (`lwjgl-vulkan` solo tiene nativos en macOS; Windows y Linux usan el Vulkan del sistema) |
| `ALEngine` | _LWJGL_ `lwjgl` y `lwjgl-openal`, con sus nativos |
| `JFXEngine` | Un runtime de JavaFX 13+ |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Nada extra: el JDK los cubre |

- En Forge, NeoForge y Fabric, WATERMeDIA incluye _WATERCoNFIG_ como un JAR anidado, y el juego ya trae las demás
  librerías.
- El launcher independiente extrae ese JAR a un archivo temporal, lo agrega al classpath de la JVM relanzada y descarga
  las demás librerías de ejecución que lista a medida que hacen falta; una librería en caché o descargada entra al
  classpath solo cuando coincide con el SHA-256 fijado al compilar.
- Una app que lo integra trae su propio classpath. Las dependencias de Gradle de desarrollo no prueban que una
  instalación de Minecraft traiga las demás librerías.
- El JAR de Binaries embebe y reubica su dependencia _XZ_, y el JAR de WATERMeDIA trae sus bindings de _JavaCPP_ y
  _FFmpeg_.

Los nativos de _FFmpeg_ cubren estas plataformas; las imágenes se decodifican en cualquier lugar donde corra Java.

| Arquitectura | Windows | Linux | macOS | Android |
| --- | --- | --- | --- | --- |
| x86_64 | ✅ | ✅ | ✅ | ⛔ |
| aarch64 | ⛔ | ✅ | ✅ | ⛔ |

> [!WARNING]
> No hay nativos de _FFmpeg_ para Windows en ARM64 ni para Android: ahí las imágenes se siguen decodificando, pero el
> video y el audio no se reproducen, y un Binaries instalado hace fallar el arranque salvo que `codecs.ffmpeg.disable`
> esté activado.

## 0.1 BINARIES Y FFMPEG

> [!IMPORTANT]
> La decodificación de video por hardware necesita una GPU y un driver que decodifiquen ese códec: NVIDIA (CUDA), Intel
> (QSV), AMD (AMF), Direct3D 11 o 12 en Windows, VideoToolbox en macOS, VAAPI, VDPAU o DRM en Linux, o
> [Vulkan](ES-AR-3-Playing-media#decodificación-con-vulkan). Cualquier otra cosa, o una GPU que no da abasto, decodifica por software, y
> `codecs.ffmpeg.hardwareAccel = false` siempre lo hace.

> [!NOTE]
> Configurable: `codecs.ffmpeg.disable`, `customPath`, `hardwareAccel`, `analyzeDuration`, `probeSize`,
> `trackPacketReads`, `cache` y `cacheMaxResponse`. Mirá sus comentarios en `config/watermedia.toml`.

_WATERMeDIA: Binaries_ necesita WATERMeDIA y carga junto con él, preparando los nativos justo después de la
configuración y antes de los módulos de red, códecs y reproductor.

- Los clientes de Minecraft lo requieren; los servidores dedicados lo pueden omitir, ya que ahí no prepara nada.
- Las apps que integran la API Java también lo pueden omitir y conservan la decodificación de imágenes y los
  resolvedores de plataformas que no usan nativos; pierden la decodificación de video y las plataformas que dependen de
  _yt-dlp_.
- Si desactivás _FFmpeg_ (`codecs.ffmpeg.disable`), se saltea la extracción.
- Las rutas nativas quedan publicadas durante toda la vida del proceso, y no hay una API aparte para iniciar o apagar
  Binaries.
- _yt-dlp_ y _BotGuard_ se descargan la primera vez que se usan y se verifican antes de correr. Las propiedades del
  sistema `watermedia.ytdlp.binary` y `watermedia.botguard.binary` apuntan a tus propios ejecutables en su lugar.

Las builds propias de _FFmpeg_ van en `codecs.ffmpeg.customPath`: una carpeta con las librerías nativas, no un programa
`ffmpeg.exe`. Pueden usar GPL, LGPL o cualquier otra licencia y versión declarada: el loader revisa las capacidades
nativas requeridas, no una lista permitida de versiones o licencias, y verifica la integridad solo de los nativos
incluidos. Igual necesitan bindings JNI compatibles con la API Java que usa WATERMeDIA, más el soporte TLS de la build
incluida (mirá [Confianza HTTPS y credenciales](ES-AR-2-Managing-links#25-confianza-https-y-credenciales)).

## 0.2 CONFIGURACIÓN

> [!NOTE]
> Todos los campos son configurables y se describen solos: su comentario en `config/watermedia.toml` es la documentación
> de cómo funcionan, y los valores los decidís vos. Cada sección de esta guía lista los campos que la afectan.

WATERMeDIA escribe su configuración en `config/watermedia.toml` dentro del directorio de trabajo, con un comentario
arriba de cada campo. Los valores por defecto andan de una, los campos que se leen al arrancar se aplican en el próximo
inicio, y cuando un backend parece no estar disponible, este archivo es el primer lugar donde fijarse.

- `codecs.*`: _FFmpeg_, la decodificación por hardware y los decodificadores de imágenes.
- `player.*`: la calidad por defecto y las cachés.
- `platforms.*`: contenido para adultos, búsqueda y cuentas de plataformas.
- `network.*`: el servidor de archivos y las solicitudes web.
