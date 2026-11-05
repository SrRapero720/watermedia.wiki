# 0. CONFIGURACIÓN INICIAL

En entornos de Minecraft nada de esto es obligatorio, salvo seguir el rango de versiones del jar: agrega WATERMeDIA como
dependencia de compilación, decláralo como dependencia obligatoria de tu mod dentro de los rangos de
[restricciones de software](ES-MX-1-Startup#11-restricciones-de-software), y el loader lo proporciona en tiempo de ejecución. Los
clientes también necesitan _WATERMeDIA: Binaries_ instalado (mira [Binaries y FFmpeg](#01-binaries-y-ffmpeg)).

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compileOnly "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.0
}
```

En aplicaciones Java personalizadas o juegos hechos en Java, el entorno debe proporcionar:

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

| Motor | Bibliotecas de ejecución extra |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` y `lwjgl-opengl`, con sus nativos |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` y `lwjgl-shaderc` (los shaders se compilan en tiempo de ejecución), con sus nativos (`lwjgl-vulkan` sólo tiene nativos en macOS; Windows y Linux usan el Vulkan del sistema) |
| `ALEngine` | _LWJGL_ `lwjgl` y `lwjgl-openal`, con sus nativos |
| `JFXEngine` | Un runtime de JavaFX 13+ |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Nada extra: el JDK los cubre |

- En Forge, NeoForge y Fabric, WATERMeDIA incluye _WATERCoNFIG_ como un JAR anidado, y el juego ya trae las demás
  bibliotecas.
- El launcher independiente extrae ese JAR a un archivo temporal, lo agrega al classpath de la JVM relanzada y descarga
  las demás bibliotecas de ejecución de su lista cuando hacen falta; una biblioteca en caché o descargada sólo entra al
  classpath si coincide con el SHA-256 fijado al compilar.
- Una app que lo integra trae su propio classpath. Las dependencias de Gradle de desarrollo no demuestran que una
  instalación de Minecraft traiga las demás bibliotecas.
- El JAR de Binaries incluye y reubica su dependencia _XZ_, y el JAR de WATERMeDIA trae sus bindings de _JavaCPP_ y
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
> La decodificación de video por hardware necesita una GPU y un controlador que decodifiquen ese códec: NVIDIA (CUDA),
> Intel (QSV), AMD (AMF), Direct3D 11 o 12 en Windows, VideoToolbox en macOS, VAAPI, VDPAU o DRM en Linux, o
> [Vulkan](ES-MX-3-Playing-media#decodificación-con-vulkan). Cualquier otra cosa, o una GPU que no se da abasto, decodifica por software, y
> `codecs.ffmpeg.hardwareAccel = false` siempre lo hace.

> [!NOTE]
> Configurable: `codecs.ffmpeg.disable`, `customPath`, `hardwareAccel`, `analyzeDuration`, `probeSize`,
> `trackPacketReads`, `cache` y `cacheMaxResponse`. Mira sus comentarios en `config/watermedia.toml`.

_WATERMeDIA: Binaries_ necesita WATERMeDIA y carga con él, preparando los nativos justo después de la configuración y
antes de los módulos de red, códecs y reproductor.

- Los clientes de Minecraft lo requieren; los servidores dedicados pueden omitirlo, ya que ahí no prepara nada.
- Las apps que integran la API Java también pueden omitirlo y conservar la decodificación de imágenes y los resolvedores
  de plataformas que no usan nativos; pierden la decodificación de video y las plataformas que dependen de _yt-dlp_.
- Desactivar _FFmpeg_ (`codecs.ffmpeg.disable`) omite la extracción.
- Las rutas nativas quedan publicadas durante toda la vida del proceso, y no hay una API aparte para iniciar o apagar
  Binaries.
- _yt-dlp_ y _BotGuard_ se descargan la primera vez que se usan y se verifican antes de correr. Las propiedades del
  sistema `watermedia.ytdlp.binary` y `watermedia.botguard.binary` apuntan a tus propios ejecutables en su lugar.

Las compilaciones personalizadas de _FFmpeg_ van en `codecs.ffmpeg.customPath`: una carpeta con las bibliotecas nativas,
no un programa `ffmpeg.exe`. Pueden usar GPL, LGPL o cualquier otra licencia y versión declaradas: el cargador revisa
las capacidades nativas requeridas, no una lista permitida de versiones o licencias, y sólo verifica la integridad de
los nativos incluidos. Aun así necesitan bindings JNI compatibles con la API Java que usa WATERMeDIA, más el soporte TLS
de la compilación incluida (mira [Confianza HTTPS y credenciales](ES-MX-2-Managing-links#25-confianza-https-y-credenciales)).

## 0.2 CONFIGURACIÓN

> [!NOTE]
> Cada campo es configurable y se describe a sí mismo: su comentario en `config/watermedia.toml` es la documentación de
> cómo funciona, y los valores son decisión tuya. Cada sección de esta guía lista los campos que la afectan.

WATERMeDIA escribe sus ajustes en `config/watermedia.toml` dentro del directorio de trabajo, con un comentario encima de
cada campo. Los valores predeterminados funcionan de fábrica, los campos que se leen al arrancar aplican en el siguiente
inicio, y cuando un backend parece no estar disponible, este archivo es el primer lugar que debes revisar.

- `codecs.*`: _FFmpeg_, la decodificación por hardware y los decodificadores de imágenes.
- `player.*`: la calidad predeterminada y las cachés.
- `platforms.*`: el contenido maduro, la búsqueda y las cuentas de plataformas.
- `network.*`: el servidor de archivos y las solicitudes web.
