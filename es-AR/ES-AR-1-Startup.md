# 1. ARRANQUE

En modloaders populares con soporte nativo como Forge, NeoForge y Fabric, el loader arranca WATERMeDIA por vos: no hace
falta que sigas esta sección.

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

Así que `steps()` es 5 con Binaries y 4 sin él, y `loading()`, `step()` y `steps()` se pueden consultar sin problema
desde cualquier hilo para una pantalla de carga.

- `start` carga cada módulo una sola vez en toda la vida del proceso. Nada se descarga de memoria nunca: no hay stop, un
  segundo `start` lanza una excepción, y un arranque fallido no se puede reintentar en el mismo proceso.
- Un directorio temporal null pasa a ser `<java.io.tmpdir>/watermedia` y un directorio de trabajo null, el actual. El
  último argumento elige el entorno de cliente; los módulos solo de cliente (Binaries, códecs, reproductor) se saltean
  su arranque en un servidor dedicado.
- Las partes opcionales (el servidor de archivos, _FFmpeg_) registran su falla en el log y quedan apagadas mientras la
  carga termina, así que revisá la capacidad que necesitás, como `CodecsAPI.ffmpegLoaded()`.
- Cualquier otra falla (la configuración, un módulo de Binaries instalado) hace que `start` lance
  `IllegalStateException` con esa falla como causa, y `loaded()` queda en false.
- `start` se niega a correr desde un hilo worker de WATERMeDIA, así que nunca lo llames desde uno de sus callbacks.

Cada API sabe por sí misma si su módulo cargó:

- `PlayerAPI.mrl` y los reproductores de `PlayerAPI.player` lanzan `IllegalStateException` hasta que arranca el módulo
  del reproductor, y siempre lo hacen en servidores dedicados.
- `NetworkAPI.upload` lanza una excepción hasta que arranca el módulo de red. Además rechaza de entrada todo lo que no
  sea un archivo existente; en cambio, un servidor remoto inalcanzable o mal configurado hace fallar el estado devuelto.
- `PlatformAPI` no necesita arranque: su registro es estático y `register`, `fetch` y `search` funcionan en cualquier
  momento. Los handlers que necesitan Binaries (YouTube, _yt-dlp_) fallan con su propia `PlatformException` hasta que
  carga, y siempre en servidores dedicados; sin el JAR de Binaries no existen, así que `fetch` devuelve null para sus
  links.
- La decodificación de imágenes en Java puro con `CodecsAPI`, `ServerMediaPlayer`, `MathUtil` y `MathEases` no necesitan
  ningún arranque.

Un reproductor es dueño de los motores que crean los suppliers que le pasás a `PlayerAPI.player`. Creá los motores de
forma diferida con suppliers, así una fuente no disponible no deja fugas de recursos nativos reservados de antemano. Tu
app es dueña de sus contextos OpenGL, Vulkan y OpenAL: liberá cada reproductor en el contexto correcto del host antes de
destruir esos contextos, y creá motores nuevos después de recargar un dispositivo o un contexto. Las librerías nativas
nunca se descargan de memoria y no pueden cambiar de versión dentro de una JVM en ejecución.

## 1.1 RESTRICCIONES DE SOFTWARE

### Launchers bloqueados

Los bootstraps de Minecraft se niegan a arrancar cuando el juego se lanzó con _TLauncher_. Lo detectan por su mod de
skins inyectado, sus clases, sus archivos en el class path, sus opciones de JVM, sus hilos y sus procesos padre, y
fallan nombrando la evidencia; los restos de una instalación vieja en el directorio del juego o en el perfil del usuario
solo dejan una advertencia en el log. Las apps que lo integran se saltean este chequeo.

### Versiones compatibles

Forge, NeoForge y Fabric cargan WATERMeDIA en clientes y servidores dedicados, y rechazan las versiones de Minecraft que
no están en esta lista:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 o una 40.x más nueva | ⛔ | 0.14 o una 0.x más nueva |
| 1.19.2 | 43.5.0 o una 43.x más nueva | ⛔ | 0.14 o una 0.x más nueva |
| 1.20.1 | 47.4.2 o una 47.x más nueva | ⛔ | 0.14 o una 0.x más nueva |
| 1.21.1 | 52.1.1 o una 52.x más nueva | 21.1.0 o una 21.1.x más nueva | 0.14 o una 0.x más nueva |
| 1.21.11 | 61.0.5 o una 61.x más nueva | 21.11.0 o una 21.11.x más nueva | 0.14 o una 0.x más nueva |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 o una 0.x más nueva |
| 26.2 | 65.x | 26.2.0.x | 0.14 o una 0.x más nueva |

- En Minecraft se acepta desde Java 17 hasta 25.
- WATERMeDIA y Binaries se aceptan entre sí desde 3.0.0 hasta 3.1.0 (sin incluirla); las builds BETA anteriores de 3.0.0
  se rechazan.
- Fabric no puede limitar una dependencia a los clientes, así que su bootstrap exige Binaries en los clientes y su
  manifiesto rechaza las versiones incompatibles de Binaries.

## 1.2 PAQUETES PÚBLICOS E INTERNOS

La API pública son los paquetes `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` y
`api.util`, sin sus subpaquetes. Todo lo demás es interno: los lectores, codificadores y estructuras de chunks de los
códecs, las colas y cachés del reproductor, las plataformas integradas, el bootstrap, `org.watermedia.tools` y los
bindings de _FFmpeg_ incluidos. Binaries también usa `org.watermedia.tools` para sus utilidades de digest, archivos y
JSON.

El JAR no declara ningún módulo de Java, así que ningún loader bloquea los paquetes internos; igual tratá ese límite
como el contrato y usá los puntos de entrada públicos, como `PlayerAPI.player` y `PlatformAPI.fetch`, en vez de las
clases internas que hay detrás. Quienes contribuyen pueden correr `gradle javadocInventory` desde la raíz del proyecto
para listar los métodos públicos sin docs, con nombres de archivo y números de línea; solo reporta, y solo revisa los
paquetes públicos listados en `public_packages` de `gradle.properties`.

> [!WARNING]
> `CodecsAPI` es experimental: `decode`, `reader`, `sniff` y `encoder`, más los `ImageReader`, `Encoder` y filtros que
> entregan, pueden cambiar o romperse en cualquier actualización sin seguir el esquema de versiones, así que ojo: no los
> uses en tus mods todavía. Los reproductores multimedia ya usan los códecs por vos, y los chequeos de estado
> (`ffmpegLoaded()`, `ffmpegError()`, `vulkanDecode()`) se pueden llamar sin problema.

## 1.3 DIAGNÓSTICO Y EJEMPLOS

Los loggers del proyecto son `watermedia` y `watermedia_binaries`; poné esos nombres en DEBUG para diagnosticar.

- Los mensajes de log del proyecto muestran los links multimedia completos, así las rutas y los IDs siguen sirviendo
  para depurar. Enmascaran las contraseñas de los links (`user:password@`), los tokens JWT sueltos, los valores de
  `Authorization` y `Cookie`, los argumentos de sesión de Minecraft y los pares `key=value` que parecen secretos (los
  logs que sube la app pasan por el mismo filtro). Las trazas de excepciones que llevan un secreto conservan su tipo,
  stack, causas y fallas suprimidas como texto sanitizado.
- Nada se agrupa por ventana de tiempo: una anomalía que se puede repetir (un buffer de cuadros corto, un layout
  rechazado, un callback que falla, una subida rechazada) se registra la primera vez que pasa en cada motor,
  reproductor, servidor o caché y después se queda callada, y las iteraciones lentas de reproducción se cuentan y se
  reportan una sola vez cuando termina la ejecución.
- _FFmpeg_ sigue escribiendo sus propias líneas de log nativas en la salida de error del proceso, por fuera de los
  loggers del proyecto y de su filtro de secretos; mandarlas por el logger del proyecto ya está listo, pero desactivado
  hasta validar macOS y Linux.
- `-Dwatermedia.glchecks=true` activa los chequeos de errores de OpenGL en la ruta de subida del motor.

`src/test/java/org/watermedia/ApiGuideExample.java` compila el uso de las fábricas para cada motor gráfico y de audio y
los dos lados de la reproducción sincronizada, el reloj y un seguidor. Su ejemplo de decodificación de imágenes, que
filtra cada cuadro con un `DownscaleFilter`, corre en `ApiGuideExampleTest`; el comportamiento de GUI, de dispositivos
de audio y de Minecraft necesita la integración de host correspondiente. Las suites de tests de reproducción y de audio
espacial cubren por separado el comportamiento real de _FFmpeg_ y de OpenAL. Las corridas de tests que arrancan con
`-Prequire_natives=true` (los jobs nativos de CI) fallan en vez de saltearse cuando faltan los nativos de _FFmpeg_.
