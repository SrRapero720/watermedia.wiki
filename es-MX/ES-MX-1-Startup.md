# 1. ARRANQUE

En los modloaders populares con soporte nativo, como Forge, NeoForge y Fabric, el loader arranca WATERMeDIA por ti: no
necesitas seguir esta sección.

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

Así que `steps()` es 5 con Binaries y 4 sin él, y `loading()`, `step()` y `steps()` se pueden consultar con seguridad
desde cualquier hilo para una pantalla de carga.

- `start` carga cada módulo una sola vez en toda la vida del proceso. Nada se descarga de la memoria: no existe un stop,
  un segundo `start` lanza una excepción, y un arranque fallido no se puede reintentar en el mismo proceso.
- Un directorio temporal null se vuelve `<java.io.tmpdir>/watermedia`, y un directorio de trabajo null, el actual. El
  último argumento elige el entorno de cliente; los módulos sólo de cliente (Binaries, códecs, reproductor) se saltan su
  arranque en un servidor dedicado.
- Las partes opcionales (el servidor de archivos, _FFmpeg_) registran su falla en el log y se quedan apagadas mientras
  la carga termina, así que revisa la capacidad que necesitas, como `CodecsAPI.ffmpegLoaded()`.
- Cualquier otra falla (la configuración, un módulo de Binaries instalado) hace que `start` lance
  `IllegalStateException` con esa falla como causa, y `loaded()` se queda en falso.
- `start` se niega a correr desde un hilo de trabajo de WATERMeDIA, así que nunca lo llames desde uno de sus callbacks.

Cada API sabe por sí misma si su módulo ya cargó:

- `PlayerAPI.mrl` y los reproductores de `PlayerAPI.player` lanzan `IllegalStateException` hasta que arranca el módulo
  del reproductor, y siempre lo hacen en servidores dedicados.
- `NetworkAPI.upload` lanza una excepción hasta que arranca el módulo de red. Además rechaza de entrada lo que no sea un
  archivo existente; en cambio, un servidor remoto inalcanzable o mal configurado hace fallar el estado devuelto.
- `PlatformAPI` no necesita arranque: su registro es estático y `register`, `fetch` y `search` funcionan en cualquier
  momento. Los handlers que necesitan Binaries (YouTube, _yt-dlp_) fallan con su propia `PlatformException` hasta que
  carga, y siempre en servidores dedicados; sin el JAR de Binaries no existen, así que `fetch` devuelve null para sus
  enlaces.
- La decodificación de imágenes en Java puro con `CodecsAPI`, `ServerMediaPlayer`, `MathUtil` y `MathEases` no necesitan
  ningún arranque.

Un reproductor es dueño de los motores que crean los proveedores que le pasas a `PlayerAPI.player`. Crea los motores de
forma diferida con proveedores, para que una fuente no disponible no deje fugas de recursos nativos reservados de
antemano. Tu app es dueña de sus contextos OpenGL, Vulkan y OpenAL: libera cada reproductor en el contexto del host que
le corresponde antes de destruir esos contextos, y crea motores nuevos después de recargar un dispositivo o contexto.
Las bibliotecas nativas nunca se descargan de la memoria ni pueden cambiar de versión dentro de una JVM en ejecución.

## 1.1 RESTRICCIONES DE SOFTWARE

### Launchers bloqueados

Los bootstraps de Minecraft se niegan a iniciar cuando _TLauncher_ lanzó el juego. Lo detectan por su mod de skins
inyectado, sus clases, sus archivos en el classpath, sus opciones de JVM, sus hilos y sus procesos padre, y fallan
nombrando la evidencia; los restos de una instalación vieja en la carpeta del juego o en el perfil del usuario sólo
dejan una advertencia en el log. Las apps que lo integran se saltan esta comprobación.

### Versiones compatibles

Forge, NeoForge y Fabric cargan WATERMeDIA en clientes y servidores dedicados, y rechazan las versiones de Minecraft
fuera de esta lista:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 o un 40.x más nuevo | ⛔ | 0.14 o un 0.x más nuevo |
| 1.19.2 | 43.5.0 o un 43.x más nuevo | ⛔ | 0.14 o un 0.x más nuevo |
| 1.20.1 | 47.4.2 o un 47.x más nuevo | ⛔ | 0.14 o un 0.x más nuevo |
| 1.21.1 | 52.1.1 o un 52.x más nuevo | 21.1.0 o un 21.1.x más nuevo | 0.14 o un 0.x más nuevo |
| 1.21.11 | 61.0.5 o un 61.x más nuevo | 21.11.0 o un 21.11.x más nuevo | 0.14 o un 0.x más nuevo |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 o un 0.x más nuevo |
| 26.2 | 65.x | 26.2.0.x | 0.14 o un 0.x más nuevo |

- En Minecraft se acepta desde Java 17 hasta Java 25.
- WATERMeDIA y Binaries se aceptan entre sí desde 3.0.0 hasta 3.1.0 (sin incluirla); las compilaciones BETA anteriores
  de 3.0.0 se rechazan.
- Fabric no puede limitar una dependencia a los clientes, así que su bootstrap exige Binaries en clientes y su
  manifiesto rechaza versiones incompatibles de Binaries.

## 1.2 PAQUETES PÚBLICOS E INTERNOS

La API pública son los paquetes `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` y
`api.util`, sin sus subpaquetes. Todo lo demás es interno: los lectores, codificadores y estructuras de chunks de los
códecs, las colas y cachés de los reproductores, las plataformas integradas, el bootstrap, `org.watermedia.tools` y los
bindings de _FFmpeg_ incluidos. Binaries también usa `org.watermedia.tools` para sus utilerías de digestos, archivos y
JSON.

El JAR no declara un módulo de Java, así que ningún loader bloquea los paquetes internos; aun así, trata esa frontera
como el contrato y usa los puntos de entrada públicos, como `PlayerAPI.player` y `PlatformAPI.fetch`, en lugar de las
clases internas que hay detrás. Quienes contribuyen pueden ejecutar `gradle javadocInventory` desde la raíz del proyecto
para listar la documentación faltante de métodos públicos con nombre de archivo y número de línea; sólo reporta, y sólo
revisa los paquetes públicos listados en `public_packages` de `gradle.properties`.

> [!WARNING]
> `CodecsAPI` es experimental: `decode`, `reader`, `sniff` y `encoder`, junto con los `ImageReader`, `Encoder` y filtros
> que entregan, pueden cambiar o romperse en cualquier actualización sin seguir el esquema de versiones, así que no los
> uses en tus mods todavía. Los reproductores multimedia ya usan los códecs por ti, y las consultas de estado
> (`ffmpegLoaded()`, `ffmpegError()`, `vulkanDecode()`) se pueden llamar con seguridad.

## 1.3 DIAGNÓSTICO Y EJEMPLOS

Los loggers del proyecto son `watermedia` y `watermedia_binaries`; ponlos en DEBUG para diagnóstico.

- Los mensajes de log del proyecto muestran los enlaces multimedia completos, así las rutas y los IDs siguen sirviendo
  para depurar. Enmascaran las contraseñas de los enlaces (`user:password@`), los tokens JWT sueltos, los valores de
  `Authorization` y `Cookie`, los argumentos de sesión de Minecraft y los pares `key=value` con pinta de secreto (las
  subidas de logs de la app pasan por el mismo filtro). Las trazas de excepciones que llevan algún secreto conservan su
  tipo, pila, causas y fallas suprimidas como texto saneado.
- Nada se acumula por ventana de tiempo: una anomalía que puede repetirse (un búfer de cuadro corto, una disposición
  rechazada, un callback que falla, una subida rechazada) se registra la primera vez que ocurre en cada motor,
  reproductor, servidor o caché y después calla, y las iteraciones lentas de reproducción se cuentan y se reportan una
  vez al terminar la ejecución.
- _FFmpeg_ todavía escribe sus propias líneas de log nativas en la salida de error del proceso, fuera de los loggers del
  proyecto y de su censura; enrutarlas por el logger del proyecto ya está listo, pero desactivado hasta validarlo en
  macOS y Linux.
- `-Dwatermedia.glchecks=true` activa las comprobaciones de errores de OpenGL en la ruta de subida del motor.

`src/test/java/org/watermedia/ApiGuideExample.java` compila el uso de las fábricas de cada motor gráfico y de audio, y
los dos lados de la reproducción sincronizada: el reloj y un seguidor. Su ejemplo de decodificación de imágenes, que
filtra cada cuadro con un `DownscaleFilter`, corre en `ApiGuideExampleTest`; el comportamiento de interfaz gráfica,
dispositivos de audio y Minecraft necesita la integración del host correspondiente. Las suites normales de pruebas de
reproducción y audio espacial cubren por separado el comportamiento real de _FFmpeg_ y OpenAL. Las ejecuciones de
pruebas iniciadas con `-Prequire_natives=true` (los jobs nativos de CI) fallan en lugar de omitirse cuando faltan los
nativos de _FFmpeg_.
