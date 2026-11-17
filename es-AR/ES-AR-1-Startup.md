# 1. ARRANQUE
En Forge, NeoForge y Fabric el loader arranca WATERMeDIA por vos: salteá esta sección.

**EJEMPLO:**
```java
import org.watermedia.WaterMedia;

WaterMedia.start("My application", temporaryDirectory, workingDirectory, true);
boolean ready = WaterMedia.loaded(); // true ONCE EVERY MODULE FINISHED; CHECK THE CAPABILITY YOU NEED TOO
String module = WaterMedia.loading(); // MODULE CURRENTLY LOADING
int step = WaterMedia.step(); // CURRENT LOADING STEP
int steps = WaterMedia.steps(); // TOTAL LOADING STEPS
```

Carga, en este orden:
- Configuración (`watermedia.toml`)
- Binaries (solo cuando su JAR está presente)
- `NetworkAPI`
- `CodecsAPI`
- `PlayerAPI`

`steps()` es 5 con Binaries y 4 sin él. Podés leer `loading()`, `step()` y `steps()` desde cualquier hilo para una
pantalla de carga.

- `start` corre una sola vez por proceso: no hay stop, un segundo `start` lanza una excepción y un arranque fallido no
  se puede reintentar.
- Con null, el directorio temporal es `<java.io.tmpdir>/watermedia` y el de trabajo, el actual. El último argumento
  dice si es un cliente; en servidores dedicados no arrancan Binaries, los códecs ni el reproductor.
- Si falla una parte opcional (el servidor de archivos, _FFmpeg_), queda apagada y la carga sigue: revisá lo que
  necesitás, como `CodecsAPI.ffmpegLoaded()`.
- Cualquier otra falla (la configuración, un Binaries instalado) hace que `start` lance `IllegalStateException` con
  esa falla como causa, y `loaded()` queda en false.
- Nunca llames a `start` desde un hilo o un callback de WATERMeDIA: lo rechaza.

Cada API sabe si su módulo cargó:

- `PlayerAPI.mrl` lanza `IllegalStateException` hasta que arranca el reproductor, y siempre en servidores dedicados.
- `NetworkAPI.upload` lanza una excepción hasta que arranca la red o si no le pasás un archivo existente; un servidor
  caído o mal configurado se reporta en el estado que devuelve.
- `PlatformAPI` no necesita arranque: `register`, `fetch` y `search` andan siempre. Las plataformas que usan Binaries
  (YouTube, _yt-dlp_) fallan con `PlatformException` hasta que carga, y siempre en servidores dedicados; sin el JAR de
  Binaries, `fetch` devuelve null para sus links.
- La decodificación de imágenes en Java puro con `CodecsAPI`, `ServerMediaPlayer`, `MathUtil` y `MathEases` no necesitan
  arranque.

El reproductor es dueño de los motores que crean tus suppliers. Pasá suppliers y no motores ya creados: si la fuente no
está, no queda nada nativo colgado. Los contextos OpenGL, Vulkan y OpenAL son tuyos: liberá cada reproductor antes de
destruirlos, y creá motores nuevos si recargás un dispositivo o un contexto. Los nativos nunca se descargan ni cambian
de versión con la JVM andando.

## 1.1 RESTRICCIONES DE SOFTWARE
### Launchers bloqueados
WATERMeDIA no arranca en Minecraft si el juego se lanzó con _TLauncher_, y el error dice qué lo delató. Los restos de
una instalación vieja solo dejan una advertencia en el log, y las apps que lo integran no hacen este chequeo.

### Versiones compatibles
Forge, NeoForge y Fabric cargan WATERMeDIA en clientes y servidores dedicados de estas versiones, y rechazan el resto:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 o una 40.x más nueva | ⛔ | 0.14 o una 0.x más nueva |
| 1.19.2 | 43.5.0 o una 43.x más nueva | ⛔ | 0.14 o una 0.x más nueva |
| 1.20.1 | 47.4.2 o una 47.x más nueva | ⛔ | 0.14 o una 0.x más nueva |
| 1.21.1 | 52.1.1 o una 52.x más nueva | 21.1.0 o una 21.1.x más nueva | 0.14 o una 0.x más nueva |
| 1.21.11 | 61.0.5 o una 61.x más nueva | 21.11.0 o una 21.11.x más nueva | 0.14 o una 0.x más nueva |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 o una 0.x más nueva |
| 26.2 | 65.x | 26.2.0.x | 0.14 o una 0.x más nueva |
| 26.3 | 66.x | 26.3.0.x | 0.14 o una 0.x más nueva |

- En Minecraft se acepta desde Java 17 hasta 25.
- WATERMeDIA y Binaries se aceptan entre sí desde 3.0.0 hasta 3.1.0 (sin incluirla); las BETA viejas de 3.0.0 no.
- Fabric no puede pedir una dependencia solo en clientes, así que ahí es el bootstrap el que exige Binaries en los
  clientes.

## 1.2 PAQUETES PÚBLICOS E INTERNOS
La API pública son los paquetes `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` y
`api.util`, sin sus subpaquetes. Todo lo demás es interno.

Nada te impide usar los internos, pero por favor usá los puntos de entrada públicos, como `PlayerAPI.player` y
`PlatformAPI.fetch`, y no toques lo que hay detrás. Si contribuís, `gradle javadocInventory` lista los métodos públicos
sin documentar.

> [!WARNING]
> `CodecsAPI` es experimental: `decode`, `reader`, `sniff`, `encoder` y los readers, codificadores y filtros que los
> rodean pueden cambiar en cualquier actualización, sin respetar el esquema de versiones. No los uses en tus mods
> todavía; los reproductores ya los usan por vos. Los chequeos de estado (`ffmpegLoaded()`, `ffmpegError()`,
> `vulkanDecode()`) sí se pueden usar.

## 1.3 DIAGNÓSTICO Y EJEMPLOS
Los loggers del proyecto son `watermedia` y `watermedia_binaries`; poné esos nombres en DEBUG para diagnosticar.

- Los logs muestran los links completos para que sirvan al depurar, pero tapan los secretos: contraseñas en links,
  tokens JWT, `Authorization`, `Cookie`, la sesión de Minecraft y cualquier `key=value` que parezca secreto. Los logs
  que sube la app pasan por el mismo filtro.
- Un problema que se repite (un buffer corto, un layout rechazado, un callback que falla, una subida rechazada) se
  registra solo la primera vez en cada motor, reproductor, servidor o caché. Las iteraciones lentas se cuentan y se
  reportan una vez al final.
- _FFmpeg_ todavía escribe sus propios logs en la salida de error, por fuera de los loggers del proyecto y de su
  filtro de secretos.
- Cada mensaje de excepción y cada línea de error lleva un código como `(wm_err:0720)`. Cada código es una constante
  `WaterMedia.ERR_*` que señala un solo lugar de WATERMeDIA, así que citalo en los reportes de bugs; **Upload Logs**
  de la app lista los que encuentra.
- `-Dwatermedia.glchecks=true` activa los chequeos de errores de OpenGL al subir cuadros.

`src/test/java/org/watermedia/ApiGuideExample.java` tiene ejemplos que compilan para cada motor y para la reproducción
sincronizada (reloj y seguidor); el de imágenes corre en `ApiGuideExampleTest`. Si contribuís, `-Prequire_natives=true`
hace que los tests fallen en vez de saltearse cuando faltan los nativos de _FFmpeg_.
