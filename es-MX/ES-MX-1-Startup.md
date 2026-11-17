# 1. ARRANQUE
En Forge, NeoForge y Fabric el loader arranca WATERMeDIA por ti: sáltate esta sección.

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
- Binaries (sólo cuando su JAR está presente)
- `NetworkAPI`
- `CodecsAPI`
- `PlayerAPI`

`steps()` es 5 con Binaries y 4 sin él. Puedes leer `loading()`, `step()` y `steps()` desde cualquier hilo para una
pantalla de carga.

- `start` corre una vez por proceso: no existe un stop, un segundo `start` lanza una excepción
  y un arranque fallido no se puede reintentar.
- Con null, el directorio temporal es `<java.io.tmpdir>/watermedia` y el de trabajo es el actual. El último
  argumento indica si es un cliente; en servidores dedicados no arrancan Binaries, los códecs ni el reproductor.
- Si falla una parte opcional (el servidor de archivos, _FFmpeg_), se queda apagada y la carga sigue: revisa lo que
  necesitas, como `CodecsAPI.ffmpegLoaded()`.
- Cualquier otra falla (la configuración, un Binaries instalado) hace que `start` lance `IllegalStateException`
  con esa falla como causa, y que `loaded()` se quede en falso.
- Nunca llames a `start` desde un hilo o callback de WATERMeDIA: lo rechaza.

Cada API sabe si su módulo ya cargó:

- `PlayerAPI.mrl` lanza `IllegalStateException` hasta que arranca el reproductor, y siempre en servidores dedicados.
- `NetworkAPI.upload` lanza una excepción hasta que arranca la red o cuando no recibe un archivo existente;
  un servidor caído o mal configurado se refleja en el estado que devuelve.
- `PlatformAPI` no necesita arranque: `register`, `fetch` y `search` siempre funcionan. Las plataformas que usan
  Binaries (YouTube, _yt-dlp_) fallan con `PlatformException` hasta que carga, y siempre en servidores dedicados;
  sin el JAR de Binaries, `fetch` devuelve null para sus enlaces.
- La decodificación de imágenes en Java puro con `CodecsAPI`, `ServerMediaPlayer`, `MathUtil` y `MathEases` no necesitan
  arranque.

El reproductor es dueño de los motores que crean tus proveedores. Pasa proveedores, no motores que ya construiste:
si la fuente no está, no queda nada nativo colgando. Los contextos OpenGL, Vulkan y OpenAL son tuyos: libera cada
reproductor antes de destruirlos, y crea motores nuevos cuando recargues un dispositivo o un contexto. Los nativos
nunca se descargan de la memoria ni cambian de versión mientras la JVM corre.

## 1.1 RESTRICCIONES DE SOFTWARE
### Launchers bloqueados
WATERMeDIA no arranca en Minecraft cuando _TLauncher_ lanzó el juego, y el error dice qué lo delató. Los restos de
una instalación vieja sólo dejan una advertencia en el log, y las apps que lo integran se saltan esta comprobación.

### Versiones compatibles
Forge, NeoForge y Fabric cargan WATERMeDIA en clientes y servidores dedicados de estas versiones,
y rechazan las demás:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 o un 40.x más nuevo | ⛔ | 0.14 o un 0.x más nuevo |
| 1.19.2 | 43.5.0 o un 43.x más nuevo | ⛔ | 0.14 o un 0.x más nuevo |
| 1.20.1 | 47.4.2 o un 47.x más nuevo | ⛔ | 0.14 o un 0.x más nuevo |
| 1.21.1 | 52.1.1 o un 52.x más nuevo | 21.1.0 o un 21.1.x más nuevo | 0.14 o un 0.x más nuevo |
| 1.21.11 | 61.0.5 o un 61.x más nuevo | 21.11.0 o un 21.11.x más nuevo | 0.14 o un 0.x más nuevo |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 o un 0.x más nuevo |
| 26.2 | 65.x | 26.2.0.x | 0.14 o un 0.x más nuevo |
| 26.3 | 66.x | 26.3.0.x | 0.14 o un 0.x más nuevo |

- En Minecraft se acepta desde Java 17 hasta Java 25.
- WATERMeDIA y Binaries se aceptan entre sí desde 3.0.0 hasta 3.1.0 (sin incluirla), pero no las viejas
  compilaciones BETA de 3.0.0.
- Fabric no puede exigir una dependencia sólo en clientes, así que ahí el bootstrap exige Binaries en los clientes.

## 1.2 PAQUETES PÚBLICOS E INTERNOS
La API pública son los paquetes `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` y
`api.util`, sin sus subpaquetes. Todo lo demás es interno.

Nada te impide meterte en lo interno, pero por favor usa los puntos de entrada públicos, como `PlayerAPI.player` y
`PlatformAPI.fetch`, y no toques lo que hay detrás. Si contribuyes, `gradle javadocInventory` lista los métodos
públicos sin documentación.

> [!WARNING]
> `CodecsAPI` es experimental: `decode`, `reader`, `sniff`, `encoder` y los lectores, codificadores y filtros que los
> acompañan pueden cambiar en cualquier actualización, sin seguir el esquema de versiones.
> No los uses en tus mods todavía; los reproductores ya los usan por ti. Las consultas de estado
> (`ffmpegLoaded()`, `ffmpegError()`, `vulkanDecode()`) se pueden usar sin riesgo.

## 1.3 DIAGNÓSTICO Y EJEMPLOS
Los loggers del proyecto son `watermedia` y `watermedia_binaries`; ponlos en DEBUG para diagnóstico.

- Los logs muestran los enlaces completos para que sirvan al depurar, pero ocultan los secretos:
  las contraseñas de los enlaces, los tokens JWT, `Authorization`, `Cookie`, la sesión de Minecraft y cualquier
  `key=value` que parezca secreto. Las subidas de logs de la app pasan por el mismo filtro.
- Un problema que se repite (un búfer corto, una disposición rechazada, un callback que falla, una subida rechazada)
  se registra sólo la primera vez en cada motor, reproductor, servidor o caché. Las iteraciones lentas se cuentan y
  se reportan una vez al final.
- _FFmpeg_ todavía escribe sus propios logs en la salida de error, fuera de los loggers del proyecto
  y de su filtro de secretos.
- Cada mensaje de excepción y cada línea de error lleva un código como `(wm_err:0720)`. Cada código es una constante
  `WaterMedia.ERR_*` que señala un solo lugar de WATERMeDIA, así que cítalo en los reportes de bugs; **Upload Logs**
  de la app lista los que encuentra.
- `-Dwatermedia.glchecks=true` activa las comprobaciones de errores de OpenGL al subir cuadros.

`src/test/java/org/watermedia/ApiGuideExample.java` tiene ejemplos que compilan para cada motor y para la
reproducción sincronizada (reloj y seguidor); el de imágenes corre en `ApiGuideExampleTest`. Si contribuyes,
`-Prequire_natives=true` hace que las pruebas fallen en lugar de omitirse cuando faltan los nativos de _FFmpeg_.
