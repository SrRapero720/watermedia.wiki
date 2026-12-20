# 0. INSTALACIÓN
En Minecraft solo sumá WATERMeDIA y _WATERMeDIA: Binaries_ como dependencias (mirá
[Binaries y FFmpeg](#01-binaries-y-ffmpeg)) y declará WATERMeDIA como requerida en tu mod, dentro de los rangos de
[restricciones de software](ES-AR-1-Startup#11-restricciones-de-software); el loader las provee al ejecutar.

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    // HEY NEWBIE CODER: implementation IN MODDING ENVIRONMENTS DOESN'T SHIP DEPENDENCIES IN YOUR BUILT JAR
    // AND IS NEEDED SO THE NEOFORGE OR FABRIC RUNTIME CAN LOAD THEM
    implementation "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.1
    implementation "com.github.SrRapero720:watermedia-binaries:$binaries_version" // FFMPEG, YT-DLP AND BOTGUARD, OPTIONAL
}
```

En aplicaciones Java propias o juegos hechos en Java, el entorno tiene que proveer:

```gradle
repositories {
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.1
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
- El launcher independiente baja las librerías que le faltan cuando hacen falta, y solo usa las que coinciden con el
  SHA-256 fijado al compilar.
- Una app que lo integra arma su propio classpath: que compile en desarrollo no garantiza que una instalación de
  Minecraft traiga esas librerías.
- Binaries trae _XZ_ adentro, y WATERMeDIA trae los bindings de _JavaCPP_ y _FFmpeg_.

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
> `cache` y `cacheMaxResponse`. Mirá sus comentarios en `config/watermedia.toml`.

_WATERMeDIA: Binaries_ carga junto con WATERMeDIA y prepara los nativos antes que la red, los códecs y el reproductor.

- Los clientes de Minecraft lo requieren; los servidores dedicados lo pueden omitir, ya que ahí no prepara nada.
- Las apps que integran la API Java también lo pueden omitir y conservan la decodificación de imágenes y los
  resolvedores de plataformas que no usan nativos; pierden la decodificación de video y las plataformas que dependen de
  _yt-dlp_.
- Si desactivás _FFmpeg_ (`codecs.ffmpeg.disable`), se saltea la extracción.
- Binaries no tiene API para arrancar o apagar: los archivos nativos quedan en su lugar durante todo el proceso.
- _yt-dlp_ y _BotGuard_ se descargan la primera vez que se usan y se verifican antes de correr. Las propiedades del
  sistema `watermedia.ytdlp.binary` y `watermedia.botguard.binary` apuntan a tus propios ejecutables en su lugar.

Para tu propia build de _FFmpeg_ (una _GPL_ con _x264_, por ejemplo), poné la carpeta con sus librerías compartidas en
`codecs.ffmpeg.customPath`. Necesita todas las librerías que carga WATERMeDIA, de una misma build de _FFmpeg_ 9:
`avutil-61`, `swresample-7`, `avcodec-63`, `avformat-63`, `swscale-10` y `avfilter-12` (archivos `.dll` en Windows,
`libavutil.so.61` o `libavutil.61.dylib` y compañía en los demás). Después carga de una de dos formas:

- Solo las librerías: corren con los bindings de _WATERMeDIA: Binaries_, así que no tenés que compilar nada. Anda en
  Windows y Linux, y una build de Windows necesita Vulkan y cualquier otra DLL que use en el `PATH`.
- Un set nativo completo: las librerías más todos los archivos `jni*` de sus bindings de JavaCPP, compilados con los
  mismos presets que WATERMeDIA. Carga por su cuenta en cualquier plataforma, incluso sin Binaries.

Una carpeta a la que le falta una librería o que trae solo parte de los archivos `jni*` se ignora con un aviso, y carga
la build incluida. Las builds sin los parches de red de WATERMeDIA rechazan los links que piden cookies o login (mirá
[Confianza HTTPS y credenciales](ES-AR-2-Managing-links#25-confianza-https-y-credenciales)). WATERMeDIA solo verifica la integridad de los
nativos incluidos.

## 0.2 CONFIGURACIÓN
> [!NOTE]
> Cada campo se explica solo en su comentario y los valores los decidís vos. Cada sección de esta guía lista los
> campos que la afectan.

WATERMeDIA escribe su configuración en `config/watermedia.toml` dentro del directorio de trabajo, con un comentario
arriba de cada campo. Los valores por defecto andan de una, los campos que se leen al arrancar se aplican en el próximo
inicio, y cuando un backend parece no estar disponible, este archivo es el primer lugar donde fijarse.

- `codecs.*`: _FFmpeg_, la decodificación por hardware y los decodificadores de imágenes.
- `player.*`: la calidad por defecto, las cachés y las listas de sitios.
- `platforms.*`: contenido para adultos, búsqueda y cuentas de plataformas.
- `network.*`: el servidor de archivos y las solicitudes web.
