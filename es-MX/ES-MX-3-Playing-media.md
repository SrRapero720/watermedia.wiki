# 3. REPRODUCCIÓN MULTIMEDIA

> [!NOTE]
> Configurable: `player.defaultQuality`, `player.cacheBudget`, `player.watertx.cache` y `player.watertx.texturesBudget`.
> Mira sus comentarios en `config/watermedia.toml`.

## 3.1 CREAR Y CONTROLAR UN REPRODUCTOR

```java
MediaPlayer player = PlayerAPI.player(mrl, 0,
        () -> PlayerAPI.glEngine(renderThread, renderExecutor),
        PlayerAPI::jsEngine);
if (player == null) {
    throw new IllegalStateException("Source is unavailable or its backend failed");
}
try {
    if (!player.start()) throw new IllegalStateException("Player refused to start");
} catch (RuntimeException | Error failure) {
    player.release();
    throw failure;
}
```

`player` devuelve null cuando la fuente sigue resolviéndose, el índice es inválido, el backend necesario no está
disponible o la construcción lanza una `Exception`; un `Error` se propaga. Revisa el estado del MRL antes de decidir si
reintentas.

- Los proveedores sólo corren cuando hacen falta, y las imágenes nunca llaman al proveedor de audio.
- Un proveedor que devuelve null omite esa salida, como `() -> null` de motor gráfico para reproducir sólo audio.
- Nunca compartas un motor entre reproductores.

`TxMediaPlayer` reproduce imágenes y animaciones compatibles, `FFMediaPlayer` reproduce audio y video con _FFmpeg_, y
`ServerMediaPlayer` es un reloj de sincronización sin decodificación ni motores nativos.

Los tres reproductores comparten los mismos controles. Los controles de reproducción devuelven `true` cuando la llamada
tuvo efecto y `false` cuando se rechazó: imposible en ese momento, después de `release()` o con una velocidad fuera de
rango; los ajustes de salida no devuelven nada.

```java
// PLAY, PAUSE AND STOP
boolean started = player.start();                 // PLAYS FROM THE BEGINNING; ALSO RESTARTS AN ENDED, STOPPED OR FAILED PLAYER
boolean startedPaused = player.startPaused();     // THE SAME, BUT LANDS PAUSED (SAFER THAN start() FOLLOWED BY pause())
boolean paused = player.pause();                  // false WHEN ALREADY PAUSED, ENDED, STOPPED OR FAILED; WHILE LOADING IT WAITS FOR THE PIPELINE
boolean resumed = player.resume();                // false UNLESS PAUSED
boolean pauseChanged = player.pause(wantPaused);  // pause() OR resume() FROM A FLAG, SUCH AS A CHECKBOX
boolean toggled = player.togglePlay();            // PAUSES, RESUMES, OR STARTS AN ENDED OR STOPPED PLAYER AGAIN
boolean stopped = player.stop();                  // STOPPED WITH time() AT 0; false WHEN ALREADY STOPPED OR NEVER STARTED

// MOVE THROUGH THE MEDIA (MILLISECONDS, CLAMPED TO THE DURATION)
boolean sought = player.seek(15_000);             // PRECISE; ON AN ENDED OR STOPPED PLAYER IT RESTARTS PAUSED AT THE TARGET
boolean soughtQuick = player.seekQuick(15_000);   // FASTER, LESS PRECISE ON VIDEO; THE SAME AS seek() ON IMAGES
boolean skipped = player.skipTime(-10_000);       // RELATIVE TO time(); NEGATIVE GOES BACK
boolean forwarded = player.forward();             // 5 SECONDS AHEAD (1 SECOND ON ANIMATIONS)
boolean rewound = player.rewind();                // 5 SECONDS BACK (1 SECOND ON ANIMATIONS)
boolean stepped = player.nextFrame();             // ONLY WHILE PAUSED AND NOT FOLLOWING A CLOCK
boolean steppedBack = player.previousFrame();     // ONLY WHILE PAUSED AND NOT FOLLOWING A CLOCK

// PLAYBACK OPTIONS
boolean speedChanged = player.speed(1.25f);       // (0, 4]; false ON LIVE STREAMS, JAVA SOUND OR A RATE THE AUDIO ENGINE REFUSES
boolean repeatChanged = player.repeat(true);      // false ONLY AFTER release()
boolean trackChanged = player.audioTrack(track);  // SEE AUDIO TRACKS AND LANGUAGES
boolean placed = player.spatialAudio(position);   // SEE SPATIAL AUDIO; false WITHOUT A SPATIAL OPENAL ENGINE

// OUTPUT SETTINGS: ALWAYS TAKEN, SO THEY RETURN NOTHING
player.volume(50);                                // 0 TO 100, CLAMPED; MUTE NEVER CHANGES IT
player.mute(true);
player.quality(MediaQuality.HIGH);                // THE CLOSEST AVAILABLE; HOT SWITCH ON VIDEO, NEXT START ON IMAGES
player.scale(1280, 720);                          // UPLOAD SIZE CAP PER AXIS, 0 FOR NO CAP
player.lod(MediaPlayer.LodLevel.FAR);             // UPLOAD SIZE BY DISTANCE: MAX 100%, CLOSE 75%, NEAR 50%, FAR 25%, FAR_AWAY 10%
player.displayTime(10_000);                       // A STILL IMAGE ENDS AFTER THIS AND NEVER LOOPS; 0 KEEPS IT UNTIL STOPPED
player.audioLanguage("es-MX");                    // PREFERRED AUDIO LANGUAGE FROM THE NEXT START

// WHAT THE MEDIA ALLOWS: ASK BEFORE SHOWING A CONTROL
boolean playable = player.canPlay();              // FROM THE FIRST SUCCESSFUL LOAD (FROM CREATION ON A CLOCK) UNTIL IT FAILS OR IS RELEASED
boolean seekable = player.canSeek();              // false UNTIL THE SOURCE OPENS, ON LIVE STREAMS AND ON STILL IMAGES
boolean speedable = player.canSpeed();            // A PURE QUERY, SAFE FROM ANY THREAD ON EVERY FRAME
boolean live = player.live();                     // false UNTIL THE SOURCE OPENS
boolean positional = player.spatial();            // POSITIONAL AUDIO IS AVAILABLE

// WHERE IT IS
MediaPlayer.Status status = player.status();      // ALSO playing(), paused(), buffering(), ended(), error()...
long time = player.time();                        // 0 BEFORE THE FIRST FRAME, THE DURATION ONCE ENDED
long duration = player.duration();                // 0 WHEN UNKNOWN OR LIVE
int buffered = player.buffered();                 // 0 TO 100: REAL PROGRESS WHILE A VIDEO LOADS OR BUFFERS; IMAGES AND CLOCKS REPORT 100 OR 0
float fps = player.fps();                         // 0 UNTIL KNOWN
Throwable failure = player.exception();           // WHY IT LANDED IN ERROR
int width = player.width();                       // UPLOADED SIZE; sourceWidth() AND sourceHeight() GIVE THE NATIVE ONE
int height = player.height();

// DRAW: ON THE RENDER THREAD, READ FRESH ON EVERY FRAME
long texture = player.texture();                  // OPENGL TEXTURE NAME OR VULKAN VkImageView HANDLE; 0 MEANS NOTHING TO DRAW

// CLEAN UP WHEN THE HOST DROPS THE SURFACE, FAILED PLAYBACK INCLUDED
player.release();                                 // IDEMPOTENT, LEAVES status() AT STOPPED; NEVER FROM A LISTENER OR PLAYBACK THREAD
```

Llama a `speed(...)` donde el contexto de audio esté activo: el reloj del reproductor sólo sigue una velocidad que el
motor de audio aceptó. El escalado y el nivel de detalle funcionan en las disposiciones de píxeles compatibles, y los
motores gráficos integrados todavía no aceptan texturas BC comprimidas.

```java
final MediaPlayer.StatusListener playlist = new MediaPlayer.StatusListener() {
    @Override
    public void onStatus(final MediaPlayer source, final MediaPlayer.Status previous, final MediaPlayer.Status current) {
        // EVERY REAL TRANSITION, ONE AT A TIME AND IN ORDER; KEEP IT SHORT AND NEVER BLOCK
        if (current != MediaPlayer.Status.ENDED) return;
        source.onStatus(this); // ENDED, STOPPED AND ERROR CONSUME THE LISTENERS: REGISTER AGAIN TO KEEP HEARING
        source.start();        // RESTARTING HERE IS FINE; source.release() NEVER IS
    }
};
player.onStatus(playlist); // ADDING IT TWICE KEEPS IT ONCE
```

- Un listener corre en el hilo que causó el cambio: un hilo de reproducción, el ticker compartido de sincronización, o
  quien llama a `status()`, `time()` o `texture()` en reproductores de imagen cuyo reloj resuelve el final de forma
  diferida.
- Nunca corre mientras el reproductor tiene tomado uno de sus candados, ni en un hilo de reproducción al que `release()`
  está esperando. `release()` entrega su `STOPPED` cuando termina y los motores ya están liberados, así que cuando corre
  ese callback ya no queda nada pendiente del reproductor.

| Estado del reproductor | Significado |
| --- | --- |
| `WAITING` | Creado y esperando las condiciones para arrancar. |
| `LOADING` | Cargando o preparando el contenido. |
| `BUFFERING` | Esperando suficientes datos para continuar. |
| `PLAYING` | Reproduciendo el contenido. |
| `PAUSED` | En pausa y listo para reanudar. |
| `STOPPED` | Detenido y listo para empezar desde el principio. |
| `ENDED` | Llegó al final del contenido. |
| `ERROR` | La reproducción tuvo una falla. |

`Status.allows(next)` dice si una pausa, reanudación, almacenamiento en búfer, final, detención o falla puede llevar un
estado directo a `next`. Arrancar, hacer seek y reiniciar van por su propio camino: un reproductor sale de `LOADING`
sólo cuando abre su tubería (o se detiene o falla), un seek en `ENDED` o `STOPPED` lo reinicia, y `STOPPED` no permite
ningún movimiento directo.

## 3.2 PISTAS DE AUDIO E IDIOMAS

Los videos doblados y los archivos con varios streams de audio reproducen su audio original (o el predeterminado) a
menos que pidas otro. Las plataformas listan las pistas de audio separadas de una fuente con la original primero, y
dentro de un archivo o un stream HLS gana el stream marcado como predeterminado.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- El orden de elección es: tu elección con `audioTrack(...)`, luego `audioLanguage(...)`, luego el original (la primera
  pista separada) o, si no hay pistas separadas, el stream predeterminado del archivo, y al final el primero. Una
  etiqueta de idioma coincide primero con la misma etiqueta y luego con el mismo idioma, así que `es-MX` toma `es-419`,
  `es` o el `spa` que trae un archivo. No hay idioma automático: sin `audioLanguage(...)` suena el original, nunca un
  doblaje automático.
- `audioTracks()` lista un `AudioTrack(track, stream, name, lang)` por cada stream de audio: primero los de la entrada
  principal y luego los de cada pista separada de `source().audioTracks()`. `track` es `AudioTrack.MAIN` o el índice de
  la pista separada, y `stream` es el índice del stream de _FFmpeg_ dentro de ella.
- Una pista separada que todavía no ha sonado aparece como una sola entrada `provisional()` (`stream` vale -1) armada
  con el nombre y el idioma de la plataforma, así que listar nunca abre todos los doblajes por adelantado. Cuando suena,
  sus streams reales toman su lugar. La lista es una instantánea inmutable que cualquier hilo puede leer.
- `audioTrack(track)` devuelve `true` cuando la elección cambió. Un reproductor que corre reconstruye su tubería en el
  tiempo actual (una transmisión en vivo se reinicia en su borde en vivo), y la elección sobrevive a los cambios de
  calidad y a los reinicios. `audioTrack()` devuelve lo que suena ahora. Los reproductores de imágenes y de servidor, y
  los que no tienen motor de audio, no listan nada.

## 3.3 ELEGIR MOTORES

El desarrollo de Vulkan va primero; OpenGL sigue soportado como backend secundario. Las decisiones de backend pertenecen
a tu capa de renderizado.

| Fábrica | Obligación del host |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | El ejecutor corre tareas en el hilo dueño del contexto OpenGL y se sigue procesando en cada cuadro mientras la reproducción o la liberación puedan esperarlo, y una vez más después de `release()`. Con ambos argumentos en null, el hilo que llama debe ser dueño del contexto. Nunca muevas un motor entre contextos. |
| `PlayerAPI.vkEngine(context)` | Proporciona un `VKContext` cuyos objetos Vulkan y mecanismo de retiro sobrevivan al motor: toma `queueLock()` alrededor de tus propios submits y presents, y corre los callbacks de `retire(...)` cuando terminen tus cuadros en curso (todos cuando el dispositivo desaparece). Para decodificar video en la GPU, mira [Decodificación con Vulkan](#decodificación-con-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Dibuja la imagen publicada desde la interfaz AWT/Swing; pasa el callback opcional al hilo de interfaz cuando haga falta. |
| `PlayerAPI.jfxEngine(onFrame)` | Necesita un runtime de JavaFX 13+; enlaza la imagen del motor con tu interfaz. Sin él, la fábrica lanza `IllegalStateException` en lugar de un error de enlace. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captura los cuadros subidos sin contexto gráfico, útil para pruebas y procesamiento de imágenes. Como todo motor y reproductor multimedia, sólo existe en un cliente; un servidor dedicado sólo puede crear relojes `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | El contexto OpenAL ya está activo y sigue válido en los hilos que hacen trabajo de audio. |
| `PlayerAPI.alEngine(true)` | El mismo contrato de OpenAL, reproduciendo con sinks mono posicionales (pares estéreo y bocinas extra). |
| `PlayerAPI.jsEngine()` | Hay un dispositivo y una línea de Java Sound disponibles; sin audio posicional. |

> [!IMPORTANT]
> **OpenGL:** convertir video YUV y en escala de grises en la GPU necesita OpenGL 3.2 core (GLSL 150); sin él, los
> cuadros se convierten a BGRA en la CPU. Subir directo desde el hilo de decodificación necesita OpenGL 4.4 o
> `ARB_buffer_storage`; los controladores más viejos suben en el hilo de render con dos búferes de píxeles.

> [!IMPORTANT]
> **Vulkan:** `queue()` debe aceptar trabajo de cómputo y de transferencia.
> - **Copia cero:** los planos decodificados llegan a la GPU sin una copia en la CPU cuando el dispositivo activa
>   `VK_EXT_external_memory_host` (`hostImportSupported()` devuelve true) y el búfer del plano está alineado a
>   `minImportedHostPointerAlignment()`; si no, el plano se copia con un búfer de staging.
> - **Conversión YUV por hardware:** los cuadros SDR de 8 bits en NV12 y YUV 4:2:0, 4:2:2 y 4:4:4 con tamaños pares y
>   sin primarios BT.2020 se convierten en el hardware del sampler cuando el dispositivo activa `samplerYcbcrConversion`
>   (Vulkan 1.1, `ycbcrSampler()` devuelve true); cualquier otra disposición usa una pasada de cómputo.
> - **Disposiciones:** además de BGRA, RGBA, YUYV y UYVY de 8 bits, una disposición necesita formatos de plano que
>   soporten muestreo, filtrado lineal y escrituras de transferencia, o cae a BGRA. RGB siempre cae a BGRA.
> - **Decodificación en la GPU:** mira [Decodificación con Vulkan](#decodificación-con-vulkan).

Las clases base de los motores son selladas: tu integración aporta contextos y ejecutores del host, no implementaciones
propias de motores. Los motores administran sus propios recursos de reproducción, incluidas texturas, fuentes de audio y
búferes.

Todo motor sigue el mismo ciclo de vida:

- `release()` es idempotente, nunca debe correr al mismo tiempo que el reproductor que alimenta al motor, y lo deja
  inerte: `released()` es verdadero y `texture()` devuelve 0.
- El reproductor revisa `supports(format, bits)` antes de subir y cae a BGRA de 8 bits cuando el motor rechaza una
  disposición.
- Las subidas nunca lanzan excepciones: una falla del controlador descarta el cuadro con un solo error en el log, y el
  último cuadro se queda en pantalla.
- Los motores de software y headless exponen un centinela distinto de cero en lugar de un identificador de GPU, así que
  compara el identificador sólo contra 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` y `frameBytes` dan el tamaño de cada plano del `format()`,
  `width()`, `height()` y `bits()` de un motor, por ejemplo para presupuestar su memoria. Los planos submuestreados
  redondean hacia arriba como _FFmpeg_, así que los tamaños impares conservan su última columna y fila de croma.

Manejo del color:

- Los motores OpenGL y Vulkan convierten el YUV con la matriz (BT.601, BT.709 o BT.2020), el rango y la posición del
  croma que declara cada video. Cuando no declara nada, lo deducen como _mpv_: BT.601 para cuadros SD (de menos de 1280
  píxeles de ancho y hasta 576 líneas de alto), BT.709 en los demás.
- El HDR en PQ y HLG se muestra como SDR, con los colores de BT.2020 llevados a BT.709 y las luces altas comprimidas
  para que un pico de 1000 nits llegue al blanco.
- Los motores de un mismo contexto OpenGL o dispositivo Vulkan construyen esa conversión una vez y la comparten.
  Desaparece con el trabajo de liberación del último motor (la tarea que `release()` encola en el ejecutor de render de
  OpenGL, o los callbacks de `VKContext.retire`), así que libera todos los motores y deja correr ese trabajo antes de
  destruir el contexto o el dispositivo.
- Los motores de software reciben BGRA que _FFmpeg_ convierte con la matriz y el rango declarados, sin mapeo de tonos
  HDR.

OpenAL necesita su contexto original activo en cada hilo que opera el reproductor, incluido el ticker de sincronización.
El motor de Java Sound serializa sus propias llamadas, así que no necesita candados extra, y reabre una línea más ancha
cuando un bloque de audio supera el búfer de la línea, descartando lo que la línea vieja aún tenía.

> [!IMPORTANT]
> **OpenAL:** el audio de 4, 6, 7 y 8 canales necesita `AL_EXT_MCFORMATS` en un motor normal (los motores espaciales
> llevan todo a estéreo), las muestras float y double en mono y estéreo necesitan `AL_EXT_FLOAT32` y `AL_EXT_DOUBLE` (el
> float envolvente viene con `AL_EXT_MCFORMATS`), y un reloj que tome en cuenta la latencia de salida del dispositivo
> necesita `AL_SOFT_source_latency`; sin ellas, el audio se convierte a lo que el dispositivo reproduce. Los
> [procesadores de entorno](#procesadores-de-entorno) que usan EFX necesitan `ALC_EXT_EFX`.

La app independiente (al abrir el JAR de WATERMeDIA) dibuja con Vulkan salvo que el usuario elija OpenGL; cuando Vulkan
no está disponible, ese inicio corre en OpenGL y se conserva la elección guardada. `-Dwatermedia.engine=opengl` o
`-Dwatermedia.engine=vulkan` cambia el motor para un solo inicio sin guardarlo. La app guarda su motor, la escala de la
interfaz (`0` sigue al monitor; si no, un factor de 1 a 3 en pasos de 0.25, que Settings muestra como `Auto`, `x1.0`,
`x1.25` y así sucesivamente), el efecto CRT y el sonido de clic en `config/app.properties` dentro de su directorio de
trabajo.

### Decodificación con Vulkan

Por defecto, `VKContext.deviceInfo()` devuelve null y los videos se decodifican en otro lado y luego se suben desde la
RAM. Sobrescríbelo con la forma en que se creó tu dispositivo (la cadena de features que le diste a `vkCreateDevice`,
que debe seguir reservada y sin cambios mientras viva el dispositivo, más las extensiones de instancia y de dispositivo
activadas y las colas creadas por familia) y _FFmpeg_ decodifica H.264, H.265 y AV1 con Vulkan Video, mientras el motor
muestrea las imágenes decodificadas sin pasar por la RAM.

> [!IMPORTANT]
> La decodificación con Vulkan necesita:
> - Una instancia y un dispositivo Vulkan 1.3 con `timelineSemaphore` y `synchronization2` activados.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` y la extensión de decodificación de cada códec que quieras
>   acelerar: `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` o `VK_KHR_video_decode_av1`.
> - Colas de sobra en tu dispositivo, o las extensiones de memoria y semáforos externos para un gemelo; ambas opciones
>   se describen abajo.
> - Nativos con Vulkan Video (`CodecsAPI.vulkanDecode()` devuelve true) y `codecs.ffmpeg.hardwareAccel` activado.

Entonces _FFmpeg_ decodifica en uno de dos lugares:

- **Tu dispositivo**, cuando también tiene colas que _FFmpeg_ puede tomar como propias: una cola con capacidad de
  cómputo (que también acepta transferencias) distinta de `queue()`, más una cola de decodificación de video, con
  `queue()` creada al final en `queueFamily()`. Todas las demás colas de todas las familias son para _FFmpeg_, que les
  envía trabajo desde sus propios hilos, así que mientras existan reproductores nunca toques esas colas ni llames a
  `vkDeviceWaitIdle`; mejor espera a tu propia cola (`vkQueueWaitIdle` bajo `queueLock()`).
- **Un gemelo**, cuando tu dispositivo no tiene esas colas pero activa `VK_KHR_external_memory_win32` y
  `VK_KHR_external_semaphore_win32` en Windows, o `VK_KHR_external_memory_fd` y `VK_KHR_external_semaphore_fd` en los
  demás. El motor crea un segundo dispositivo en la misma GPU con tu cadena de features y tus extensiones, _FFmpeg_
  decodifica ahí, y el motor importa cada imagen decodificada a tu dispositivo. Tus colas siguen siendo sólo tuyas.

De cualquier forma, libera todos los reproductores antes de destruir el dispositivo o su instancia: _FFmpeg_ los usa,
gemelo incluido, hasta que desaparece su último decodificador.

> [!IMPORTANT]
> Los videos 4:2:2, 4:4:4 y de 12 bits sólo se decodifican en la GPU con _libplacebo_, que convierte cualquier
> disposición decodificada a RGBA en SDR (con mapeo de tonos del HDR). Necesita `hostQueryReset`,
> `runtimeDescriptorArray`, `shaderStorageImageArrayNonUniformIndexing` y `maintenance4` en el dispositivo que
> decodifica y, en tu propio dispositivo, una segunda cola en `queueFamily()`; un gemelo activa esas features por su
> cuenta cuando la GPU las tiene. Sin _libplacebo_, sólo los streams 4:2:0 (de 8 y 10 bits) se decodifican en la GPU, y
> el motor los convierte con sus propios shaders.

## 3.4 AUDIO ESPACIAL

Crea un motor OpenAL con `PlayerAPI.alEngine(true)` antes de construir el reproductor. El modo espacial queda fijo
durante toda la vida del motor: _FFmpeg_ lleva las fuentes estéreo y envolventes a estéreo (el canal central llega a
ambos lados y las fuentes mono siguen en mono) y el motor las reproduce con sinks, que son fuentes mono posicionales. La
fábrica `alEngine()` normal reproduce todos los canales en una sola fuente seca y relativa al oyente, aunque las
disposiciones que el dispositivo no puede reproducir aún pueden convertirse a la cantidad de canales más cercana. Java
Sound devuelve `false` en las actualizaciones espaciales y no expone una fuente nativa.

El motor arranca con un solo sink, el primario, que reproduce audio `Mix.MONO` seco y relativo al oyente. Pasa un estado
`SpatialAudio` para ubicarlo en el mundo, o `null` para volver a la reproducción seca y relativa al oyente. El volumen,
el silenciado, la velocidad, la pausa y el seguimiento del reloj (`sync`) no dependen de la configuración espacial y
llegan a todos los sinks.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Crea el motor, actualízalo y libéralo en el ejecutor de sonido del host, con el contexto OpenAL original activo. El host
es dueño del dispositivo, el contexto y el oyente, y éstos deben sobrevivir a todos los reproductores que los usan.

- `FFMediaPlayer` usa hilos de reproducción privados y, como la reproducción ordinaria con `ALEngine`, actualmente
  necesita que el contexto de la fuente sea el contexto activo del proceso en esos hilos. No se admiten hosts que
  expongan su contexto de audio sólo mediante una vinculación local al hilo: vincularlo sólo en el hilo de sonido de
  quien llama no basta.
- Las operaciones nativas del motor rechazan un contexto distinto o ausente; nunca cambian ni recrean el contexto del
  host.
- Libera los reproductores antes de recargar el dispositivo y luego crea motores nuevos en el contexto nuevo.
- `FFMediaPlayer.release()` interrumpe y espera a su tubería de reproducción antes de borrar la fuente de audio; córrelo
  antes de destruir el contexto, nunca como callback de esa tubería.

`SpatialAudio` valida posiciones finitas que quepan en un float de OpenAL, `0 < referenceDistance < maxDistance` y un
rolloff finito y no negativo; un rolloff de cero apaga la atenuación por distancia. El modelo de distancia del host
decide cómo atenúan el audio estos parámetros, y la API nunca toca el modelo global de distancia, el oyente ni la
velocidad de la fuente, así que `maxDistance` no es un radio de silencio universal en todos los modelos de OpenAL.

### Sinks: pares estéreo y bocinas extra

Una sola decodificación alimenta todos los sinks de un motor espacial, así que una imagen estéreo o una bocina puesta en
otro lugar no cuesta una segunda descarga ni decodificación. Cada sink reproduce una `ALEngine.Mix` del audio
decodificado: `LEFT`, `RIGHT` o `MONO` (el promedio de ambos). Una fuente mono reproduce las mismas muestras en todas
las mezclas, así que un par estéreo nunca se queda callado con contenido mono.

```java
// A STEREO PICTURE: THE PRIMARY TURNS INTO THE LEFT EDGE AND A NEW SINK PLAYS THE RIGHT ONE
final ALEngine.Sink left = player.sinks().get(0);
left.mix(ALEngine.Mix.LEFT);
final ALEngine.Sink right = player.addSink(ALEngine.Mix.RIGHT);
left.spatialAudio(new SpatialAudio(leftX, y, z, 8.0f, 64.0f, 1.0f, false, environment));
right.spatialAudio(new SpatialAudio(rightX, y, z, 8.0f, 64.0f, 1.0f, false, environment));

// A SPEAKER BLOCK: ONE MORE SINK AT ITS OWN POSITION, RELEASED WHEN THE BLOCK GOES AWAY
final ALEngine.Sink speaker = player.addSink(ALEngine.Mix.MONO);
speaker.spatialAudio(new SpatialAudio(speakerX, speakerY, speakerZ, 8.0f, 64.0f, 1.0f, false, environment));
speaker.release();
```

- El sink primario es dueño de `player.audioSource()`. Lleva el reloj del contenido y vive lo mismo que el motor; su
  `release()` devuelve `false`. `player.sinks()` lista primero al primario, y tanto `sinks()` como `addSink(...)` dan
  una lista vacía o `null` sin un motor OpenAL espacial.
- Todos los sinks encolan las mismas muestras, y reproducir, pausar, vaciar, la velocidad y el volumen corren en un solo
  lote sobre todos, así que un par estéreo queda alineado muestra por muestra. Agregar un sink durante la reproducción,
  o cambiar una mezcla en contenido estéreo, reconstruye todas las colas sobre la muestra del primario, lo que pausa los
  sinks por cerca de una actualización del mezclador.
- Cada sink tiene su propio `spatialAudio(...)`: el adaptador de entorno recibe la fuente de ese sink en `process` y
  `reset`, y `sink.release()` lo reinicia antes de borrar la fuente. Liberar el reproductor libera todos los sinks.
- Agrega, cambia y libera sinks en el ejecutor de sonido del host con el contexto del motor activo, como cualquier otra
  actualización espacial. Sus consultas (`source()`, `mix()`, `spatialAudio()`, `released()`) no necesitan contexto.
- Un host puede adoptar la fuente de un sink en su propio sistema de sonido y escribir su ganancia, tono y posición,
  pero nunca debe reproducir, encolar, desencolar ni borrar esa fuente: el motor es dueño de su transporte y sus
  búferes. Un sink nuevo arranca con la ganancia y el tono actuales del motor.

### Procesadores de entorno

El último argumento de `SpatialAudio` es un `SpatialAudio.Environment` opcional que aplica tus propios efectos, como
oclusión o reverberación, a cada fuente OpenAL. Es la puerta para los mods de sonido espacial: escribe un adaptador
pequeño en tu mod que les pase cada fuente, y cárgalo sólo cuando ese mod esté presente.

```java
final SpatialAudio.Environment environment = new SpatialAudio.Environment() {
    @Override
    public void process(final int source, final SpatialAudio audio) {
        // EVERY spatialAudio(...) UPDATE: APPLY YOUR WHOLE ENVIRONMENT (EFX FILTERS AND SENDS) TO source
    }

    @Override
    public void reset(final int source) {
        // THE PROCESSOR IS REPLACED, REMOVED OR THE SINK IS RELEASED: REMOVE YOUR EFFECTS FROM source
    }
};
player.spatialAudio(new SpatialAudio(x, y, z, 8.0f, 64.0f, 1.0f, false, environment));
```

- Conserva una sola instancia estable del procesador entre actualizaciones, y llama a `spatialAudio(...)` desde el
  ejecutor de sonido del host con el contexto activo.
- Cada actualización restaura la posición original en el mundo y limpia los filtros y envíos auxiliares anteriores de la
  fuente antes de llamar a `process`, así que un procesador puede mover `AL_POSITION` y debe aplicar su entorno completo
  en cada llamada.
- Limita la frecuencia de las actualizaciones en el host en lugar de salir antes dentro del procesador, y reparte muchos
  reproductores entre varios ticks.
- El motor borra sólo su propia fuente y sus búferes, nunca los filtros ni las ranuras de efectos del procesador.
- Si `process` o `reset` lanzan una excepción, los efectos de la fuente se limpian y la excepción se propaga; un `reset`
  que falla no puede impedir que se borre la fuente durante la liberación.
- `auxOnly = true` le pide al procesador una salida sólo de reflexiones; por sí solo no silencia la ruta directa, así
  que silencia el reproductor cuando necesites silencio estricto.
- El procesador sólo corre durante tus actualizaciones explícitas, nunca desde el bucle de decodificación o reproducción
  de _FFmpeg_. El posicionamiento básico funciona sin EFX; un procesador que use EFX necesita un dispositivo que lo
  exponga.

### Verificación

`SpatialAudioTest` cubre el rechazo de argumentos inválidos, las coordenadas y la atenuación de una fuente OpenAL real,
la restauración del origen en el callback, la limpieza de efectos, el manejo de excepciones, los contextos que no
coinciden y las llamadas tardías después de la liberación. También genera un WAV estéreo y lo reproduce con
`FFMediaPlayer`, revisando que la decodificación estéreo llegue a cada sink como PCM mono en búferes reales de OpenAL.
`ALSinkTest` cubre el conjunto de sinks, las mezclas en cada tipo de muestra, los controles en lote, la contrapresión,
los sinks que se unen sobre la muestra del primario y la recuperación tras un vaciado de búfer. Las pruebas de
dispositivo necesitan un dispositivo de salida OpenAL, y los casos de decodificación también necesitan los nativos de
_FFmpeg_.

## 3.5 REPRODUCCIÓN SINCRONIZADA

`PlayerAPI.serverPlayer()` construye un `ServerMediaPlayer`, un reloj sin contenido ni motores que corre en cualquiera
de los dos lados. Es dueño de las cuentas del tiempo: el arranque, la pausa, el seek, la velocidad, la repetición y la
vuelta del ciclo o la transición a `ENDED` corren sobre el reloj del sistema, y cada cambio exitoso incrementa
`revision()`. El host es dueño de todo lo demás: quién puede manejar el reloj, cómo llegan sus instantáneas a los
clientes y dónde se guarda su posición. Los motores y reproductores no tienen constructores públicos: toda instancia
sale de `PlayerAPI`.

```java
ServerMediaPlayer clock = PlayerAPI.serverPlayer();
clock.syncDuration(durationMs);
clock.start();
// ON EVERY SERVER TICK: SEND clock.snapshot() WITH YOUR OWN PACKET WHEN clock.revision() MOVED
MediaPlayer player = PlayerAPI.player(mrl, gfxSupplier, sfxSupplier);
player.sync(snapshot); // ON THE CLIENT, FOR EVERY SNAPSHOT RECEIVED
```

Un reproductor al que le pasas una instantánea con `sync(PlayerState)` (o `sync(ByteBuffer)` para la forma codificada)
sigue al reloj desde entonces. Cada 50 ms:

- Refleja el estado de la instantánea: arranque, pausa y detención. Una instantánea en `BUFFERING`, que sólo trae una
  construida a mano, se mantiene como una pausa.
- Adopta su repetición y su velocidad.
- Regresa la reproducción con un `seekQuick` limitado en frecuencia cuando `drift()` supera `tolerance(ms)` (un segundo
  por defecto).

La última instantánea recibida siempre gana, así que envíalas en el orden en que el reloj las produjo. `authority()`
devuelve esa instantánea, `authorityTime()` extrapola dónde va el reloj ahora y `following()` dice si un reproductor
sigue a uno. La corrección nunca recorta la velocidad de reproducción; se omite mientras el reproductor carga o almacena
en búfer, y toma el camino corto alrededor de la frontera del ciclo en contenido que se repite.

Un control llamado sobre un reproductor que sigue al reloj se aplica de inmediato y lo deshace el siguiente tick que no
esté de acuerdo, así que manda los controles del usuario al reloj con tus propios paquetes y deja que la instantánea
traiga el resultado. El avance por cuadros se rechaza mientras sigue al reloj, y el volumen, el silenciado, el escalado
y el audio espacial siempre se quedan locales.

El reloj mantiene su posición (cero después de `start()`) hasta que `syncDuration(ms)` o `live(true)` le dicen sobre qué
línea de tiempo corre. Reporta la duración una vez desde un cliente que abrió la fuente (el primer valor positivo gana
por toda la vida del reloj y los valores distintos posteriores se ignoran), y restaura una posición guardada con
`syncTime(ms)` después de arrancar el reloj, porque `start()` reinicia desde cero. `canSeek()` es falso y `seek(...)`
devuelve `false` hasta conocer una duración, y siempre en una sesión en vivo. `release()` congela la posición y deja el
reloj en `STOPPED` con una revisión nueva, así que guarda y envía esa última instantánea antes de soltarlo, o los
reproductores seguirán extrapolando la anterior. Libera cada reproductor cuando termine su sesión del host.

### Formato de la instantánea

`MediaPlayer.PlayerState` es un record fijo de 27 bytes en big-endian (versión, revisión, estado, tiempo, duración,
velocidad, banderas). `PlayerState.read(ByteBuffer)` consume sólo esos bytes y deja los datos posteriores para tu
transporte; el orden de bytes del propio búfer no importa, y un payload rechazado deja la posición intacta. Revisa en tu
transporte quién envió una instantánea: la biblioteca nunca identifica a los participantes.
