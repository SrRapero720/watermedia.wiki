# 3. REPRODUCCIÓN MULTIMEDIA

> [!NOTE]
> Configurable: `player.defaultQuality`, `player.cacheBudget`, `player.watertx.cache` y `player.watertx.texturesBudget`.
> Mirá sus comentarios en `config/watermedia.toml`.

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

`player` devuelve null cuando la fuente todavía se está resolviendo, el índice es inválido, el backend necesario no está
disponible o la construcción lanza una `Exception`; un `Error` se propaga. Revisá el estado del MRL antes de decidir si
reintentás.

- Los suppliers corren solo cuando hace falta, y las imágenes nunca llaman al supplier de audio.
- Un supplier que devuelve null omite esa salida, como `() -> null` como motor gráfico para reproducir solo audio.
- Nunca compartas un motor entre reproductores.

`TxMediaPlayer` reproduce las imágenes y animaciones soportadas, `FFMediaPlayer` reproduce audio y video con _FFmpeg_, y
`ServerMediaPlayer` es un reloj de sincronización sin decodificación ni motores nativos.

Los tres reproductores comparten los mismos controles. Los controles de reproducción devuelven `true` cuando la llamada
tuvo efecto y `false` cuando se rechazó: imposible en este momento, después de `release()` o con una velocidad fuera de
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

Llamá a `speed(...)` donde el contexto de audio esté activo: el reloj del reproductor solo sigue una velocidad que el
motor de audio aceptó. El escalado y el nivel de detalle funcionan con los layouts de píxeles soportados, y los motores
gráficos incluidos todavía no aceptan texturas comprimidas BC.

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

- Un listener corre en el hilo que haya provocado el cambio: un hilo de reproducción, el ticker compartido de
  sincronización, o quien llame a `status()`, `time()` o `texture()` en los reproductores de imágenes cuyo reloj
  resuelve el final de forma perezosa.
- Nunca corre mientras el reproductor tiene tomado uno de sus locks, ni en un hilo de reproducción al que `release()`
  está esperando. `release()` entrega su `STOPPED` una vez que termina y los motores quedan liberados, así que cuando
  corre ese callback no queda nada pendiente del reproductor.

| Estado del reproductor | Significado |
| --- | --- |
| `WAITING` | Creado y esperando las condiciones de arranque. |
| `LOADING` | Cargando o preparando el contenido. |
| `BUFFERING` | Esperando suficientes datos para seguir. |
| `PLAYING` | Reproduciendo el contenido. |
| `PAUSED` | En pausa y listo para continuar. |
| `STOPPED` | Detenido y listo para arrancar desde el principio. |
| `ENDED` | Llegó al final del contenido. |
| `ERROR` | La reproducción se topó con una falla. |

`Status.allows(next)` indica si una pausa, una reanudación, un buffering, un final, una detención o una falla pueden
llevar un estado directo a `next`. Arrancar, saltar (seek) y reiniciar van por sus propios caminos: un reproductor sale
de `LOADING` solo cuando se abre su pipeline (o cuando se detiene o falla), un salto en `ENDED` o `STOPPED` lo reinicia,
y `STOPPED` no permite ningún paso directo.

## 3.2 PISTAS DE AUDIO E IDIOMAS

Los videos doblados y los archivos con varios streams de audio reproducen su audio original (o el predeterminado) salvo
que pidas otra cosa. Las plataformas listan las pistas de audio separadas de una fuente con la original primero, y
adentro de un archivo o de un stream HLS gana el stream marcado como predeterminado.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- El orden de elección es: lo que elegiste con `audioTrack(...)`, después `audioLanguage(...)`, después la original (la
  primera pista separada) o, sin pistas separadas, el stream predeterminado del archivo, y después el primero. Una
  etiqueta de idioma coincide primero con la misma etiqueta y después con el mismo idioma, así que `es-MX` toma
  `es-419`, `es` o el `spa` que traiga un archivo. No hay idioma automático: sin `audioLanguage(...)` suena la original,
  nunca un doblaje automático.
- `audioTracks()` lista un `AudioTrack(track, stream, name, lang)` por cada stream de audio: primero los de la entrada
  principal, después cada pista separada de `source().audioTracks()`. `track` es `AudioTrack.MAIN` o el índice de la
  pista separada, y `stream` es el índice de stream de _FFmpeg_ adentro de ella.
- Una pista separada que todavía no sonó aparece como una sola entrada `provisional()` (`stream` es -1) armada con el
  nombre y el idioma de la plataforma, así listar nunca abre todos los doblajes de entrada. Una vez que suena, sus
  streams reales toman su lugar. La lista es una instantánea inmutable que cualquier hilo puede leer.
- `audioTrack(track)` devuelve `true` cuando la elección cambió. Un reproductor en marcha reconstruye su pipeline en el
  tiempo actual (un stream en vivo vuelve a arrancar en su borde), y la elección sobrevive a los cambios de calidad y a
  los reinicios. `audioTrack()` devuelve lo que suena ahora. Los reproductores de imágenes y de servidor, y los
  reproductores sin motor de audio, no listan nada.

## 3.3 ELEGIR MOTORES

El desarrollo de Vulkan va primero; OpenGL sigue soportado como backend secundario. Las decisiones de backend le
corresponden a tu capa de renderizado.

| Fábrica | Obligación del host |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | El executor corre tareas en el hilo dueño del contexto OpenGL y se tiene que seguir bombeando en cada cuadro mientras la reproducción o la liberación puedan estar esperándolo, una vez más también después de `release()`. Con los dos argumentos en null, el hilo que llama tiene que ser el dueño del contexto. Nunca muevas un motor entre contextos. |
| `PlayerAPI.vkEngine(context)` | Pasá un `VKContext` cuyos objetos de Vulkan y mecanismo de retiro sobrevivan al motor: tomá `queueLock()` alrededor de tus propios submits y presents, y ejecutá los callbacks de `retire(...)` una vez que terminen tus cuadros en vuelo (todos cuando el dispositivo desaparece). Para decodificar video en la GPU, mirá [Decodificación con Vulkan](#decodificación-con-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Pintá la imagen publicada desde la UI de AWT/Swing; pasá el callback opcional al hilo de la UI según haga falta. |
| `PlayerAPI.jfxEngine(onFrame)` | Necesita un runtime de JavaFX 13+; enlazá la imagen del motor a tu UI. Sin él, la fábrica lanza `IllegalStateException` en vez de un error de linkeo. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captura los cuadros subidos sin un contexto gráfico, re útil para tests y procesamiento de imágenes. Como todo motor y todo reproductor multimedia, solo existe en un cliente; un servidor dedicado solo puede crear relojes `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | El contexto OpenAL ya está activo y sigue siendo válido en los hilos que hacen el laburo de audio. |
| `PlayerAPI.alEngine(true)` | El mismo contrato de OpenAL, reproduciendo con sinks mono posicionales (pares estéreo y parlantes extra). |
| `PlayerAPI.jsEngine()` | Hay un dispositivo y una línea de Java Sound disponibles; sin audio posicional. |

> [!IMPORTANT]
> **OpenGL:** convertir video YUV y en escala de grises en la GPU necesita OpenGL 3.2 core (GLSL 150); sin eso, los
> cuadros se convierten a BGRA en la CPU. Subir directo desde el hilo de decodificación necesita OpenGL 4.4 o
> `ARB_buffer_storage`; los drivers más viejos suben en el hilo de render a través de dos pixel buffers.

> [!IMPORTANT]
> **Vulkan:** `queue()` tiene que aceptar trabajo de cómputo y de transferencia.
> - **Zero copy:** los planos decodificados llegan a la GPU sin una copia en la CPU cuando el dispositivo habilita
>   `VK_EXT_external_memory_host` (`hostImportSupported()` devuelve true) y el buffer del plano está alineado a
>   `minImportedHostPointerAlignment()`; si no, el plano se copia a través de un staging buffer.
> - **Conversión YUV por hardware:** los cuadros SDR de 8 bits NV12 y YUV 4:2:0, 4:2:2 y 4:4:4 con tamaños pares y sin
>   primarios BT.2020 se convierten en el hardware del sampler cuando el dispositivo habilita `samplerYcbcrConversion`
>   (Vulkan 1.1, `ycbcrSampler()` devuelve true); cualquier otro layout usa un pase de cómputo.
> - **Layouts:** además de BGRA, RGBA, YUYV y UYVY de 8 bits, un layout necesita formatos de plano que soporten
>   muestreo, filtrado lineal y escrituras de transferencia, o cae en BGRA. RGB siempre cae en BGRA.
> - **Decodificación en la GPU:** mirá [Decodificación con Vulkan](#decodificación-con-vulkan).

Las clases base de los motores son sealed: tu integración aporta contextos y executors del host, no implementaciones
propias de motores. Los motores manejan sus propios recursos de reproducción, incluidas las texturas, las fuentes de
audio y los buffers.

Todos los motores siguen un mismo ciclo de vida:

- `release()` es idempotente, nunca tiene que correr al mismo tiempo que el reproductor que alimenta al motor, y lo deja
  inerte: `released()` es true y `texture()` devuelve 0.
- El reproductor revisa `supports(format, bits)` antes de subir y vuelve a BGRA de 8 bits cuando el motor rechaza un
  layout.
- Las subidas nunca lanzan excepciones: una falla del driver descarta el cuadro con un solo error en el log, y el último
  cuadro queda en pantalla.
- Los motores por software y headless exponen un centinela distinto de cero en vez de un handle de GPU, así que compará
  el handle solo contra 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` y `frameBytes` calculan el tamaño de cada plano del `format()`,
  `width()`, `height()` y `bits()` de un motor, por ejemplo para presupuestar su memoria. Los planos submuestreados
  redondean para arriba como _FFmpeg_, así que los tamaños impares conservan su última columna y su última fila de
  croma.

Manejo del color:

- Los motores OpenGL y Vulkan convierten YUV con la matriz (BT.601, BT.709 o BT.2020), el rango y la posición de croma
  que declara cada video. Cuando no declara nada, adivinan como _mpv_: BT.601 para cuadros SD (de menos de 1280 píxeles
  de ancho y hasta 576 líneas de alto), y BT.709 para el resto.
- El HDR PQ y HLG se muestra como SDR, con los colores BT.2020 mapeados a BT.709 y las luces altas comprimidas para que
  un pico de 1000 nits llegue al blanco.
- Los motores sobre un mismo contexto OpenGL o dispositivo Vulkan arman esa conversión una sola vez y la comparten. Se
  va con el trabajo de liberación del último motor (la tarea que `release()` encola en el executor de render de OpenGL,
  o los callbacks de `VKContext.retire`), así que liberá cada motor y dejá que ese trabajo corra antes de destruir el
  contexto o el dispositivo.
- Los motores por software reciben BGRA que _FFmpeg_ convierte con la matriz y el rango declarados, sin tone mapping de
  HDR.

OpenAL necesita su contexto original activo en cada hilo que maneja el reproductor, incluido el ticker de
sincronización. El motor de Java Sound serializa sus propias llamadas, así que no necesita locks extra, y reabre una
línea más grande cuando un bloque de audio supera el buffer de la línea, descartando lo que la línea vieja todavía
tenía.

> [!IMPORTANT]
> **OpenAL:** el audio de 4, 6, 7 y 8 canales necesita `AL_EXT_MCFORMATS` en un motor común (los motores espaciales
> mezclan todo a estéreo), las muestras float y double en mono y estéreo necesitan `AL_EXT_FLOAT32` y `AL_EXT_DOUBLE`
> (el float surround viene con `AL_EXT_MCFORMATS`), y un reloj que tenga en cuenta la latencia de salida del dispositivo
> necesita `AL_SOFT_source_latency`; sin eso, el audio se convierte a lo que el dispositivo reproduce. Los
> [procesadores de entorno](#procesadores-de-entorno) que usan EFX necesitan `ALC_EXT_EFX`.

La app independiente (abrir el JAR de WATERMeDIA) renderiza con Vulkan salvo que el usuario elija OpenGL; cuando Vulkan
no está disponible, corre ese inicio en OpenGL y mantiene la elección guardada. `-Dwatermedia.engine=opengl` o
`-Dwatermedia.engine=vulkan` fuerza el motor para un solo inicio sin guardarlo. La app guarda su motor, la escala de la
interfaz (`0` sigue al monitor; si no, un factor de 1 a 3 en pasos de 0.25, que en Settings se muestra como `Auto`,
`x1.0`, `x1.25` y así), el efecto CRT y el sonido de clic en `config/app.properties` dentro de su directorio de trabajo.

### Decodificación con Vulkan

Por defecto, `VKContext.deviceInfo()` devuelve null y los videos se decodifican en otro lado y después se suben desde la
RAM. Sobrescribilo con la forma en que se creó tu dispositivo (la cadena de features que le pasaste a `vkCreateDevice`,
que tiene que seguir reservada y sin cambios mientras viva el dispositivo, más las extensiones de instancia y de
dispositivo habilitadas y las colas creadas por familia) y _FFmpeg_ decodifica H.264, H.265 y AV1 con Vulkan Video,
mientras el motor muestrea las imágenes decodificadas sin pasar por la RAM.

> [!IMPORTANT]
> La decodificación con Vulkan necesita:
> - Una instancia y un dispositivo Vulkan 1.3 con `timelineSemaphore` y `synchronization2` habilitados.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` y la extensión de decodificación de cada códec que quieras
>   acelerar: `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` o `VK_KHR_video_decode_av1`.
> - Colas libres en tu dispositivo, o las extensiones de memoria y semáforos externos para un gemelo, las dos opciones
>   explicadas abajo.
> - Nativos con Vulkan Video (`CodecsAPI.vulkanDecode()` devuelve true) y `codecs.ffmpeg.hardwareAccel` activado.

Entonces _FFmpeg_ decodifica en uno de dos lugares:

- **Tu dispositivo**, cuando además tiene colas de las que _FFmpeg_ se puede adueñar: una cola con capacidad de cómputo
  (que también acepta transferencias) distinta de `queue()`, más una cola de decodificación de video, con `queue()`
  creada última en `queueFamily()`. Todas las demás colas de cada familia pasan a _FFmpeg_, que les hace submit desde
  sus propios hilos, así que mientras existan reproductores nunca toques esas colas ni llames a `vkDeviceWaitIdle`;
  esperá en tu propia cola (`vkQueueWaitIdle` con `queueLock()` tomado).
- **Un gemelo**, cuando tu dispositivo no tiene esas colas pero habilita `VK_KHR_external_memory_win32` y
  `VK_KHR_external_semaphore_win32` en Windows, o `VK_KHR_external_memory_fd` y `VK_KHR_external_semaphore_fd` en el
  resto. El motor crea un segundo dispositivo en la misma GPU con tu cadena de features y tus extensiones, _FFmpeg_
  decodifica ahí, y el motor importa cada imagen decodificada a tu dispositivo. Tus colas siguen siendo tuyas.

Sea como sea, liberá cada reproductor antes de destruir el dispositivo o su instancia: _FFmpeg_ los usa, gemelo
incluido, hasta que se va su último decodificador.

> [!IMPORTANT]
> Los videos 4:2:2, 4:4:4 y de 12 bits solo se decodifican en la GPU con _libplacebo_, que convierte cada layout
> decodificado en RGBA SDR (con tone mapping del HDR). Necesita `hostQueryReset`, `runtimeDescriptorArray`,
> `shaderStorageImageArrayNonUniformIndexing` y `maintenance4` en el dispositivo que decodifica y, en tu propio
> dispositivo, una segunda cola en `queueFamily()`; un gemelo habilita esas features por su cuenta cuando la GPU las
> tiene. Sin _libplacebo_, solo los streams 4:2:0 (de 8 y 10 bits) se decodifican en la GPU, y el motor los convierte
> con sus propios shaders.

## 3.4 AUDIO ESPACIAL

Creá un motor OpenAL con `PlayerAPI.alEngine(true)` antes de armar el reproductor. El modo espacial queda fijo durante
toda la vida del motor: _FFmpeg_ mezcla las fuentes estéreo y surround a estéreo (el canal central llega a los dos
lados, las fuentes mono siguen en mono) y el motor las reproduce con sinks, que son fuentes mono posicionales. La
fábrica común `alEngine()` reproduce todos los canales en una sola fuente seca y relativa al oyente, aunque los layouts
que el dispositivo no puede reproducir igual se pueden convertir a la cantidad de canales más cercana. Java Sound
devuelve `false` en las actualizaciones espaciales y no expone ninguna fuente nativa.

El motor arranca con un sink, el primario, que reproduce audio `Mix.MONO` seco y relativo al oyente. Pasale un estado
`SpatialAudio` para ubicarlo en el mundo, o `null` para volver a la reproducción seca y relativa al oyente. El volumen,
el mute, la velocidad, la pausa y el seguimiento del reloj (`sync`) no dependen de los ajustes espaciales y llegan a
todos los sinks.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Creá el motor, actualizalo y liberalo en el executor de sonido del host, con el contexto OpenAL original activo. El host
es dueño del dispositivo, el contexto y el oyente, y tienen que sobrevivir a todos los reproductores que los usan.

- `FFMediaPlayer` usa hilos de reproducción privados y, como la reproducción común de `ALEngine`, hoy necesita que el
  contexto de la fuente sea el contexto activo del proceso en esos hilos. Los hosts que exponen su contexto de audio
  solo con un enlace thread-local no están soportados: enlazarlo nada más en el hilo de sonido del que llama no alcanza.
- Las operaciones nativas del motor rechazan un contexto distinto o ausente; nunca cambian ni recrean el contexto del
  host.
- Liberá los reproductores antes de recargar un dispositivo, y después creá motores nuevos en el contexto nuevo.
- `FFMediaPlayer.release()` interrumpe y espera (join) su pipeline de reproducción antes de borrar la fuente de audio;
  correlo antes de que se destruya el contexto, nunca como callback desde ese pipeline.

`SpatialAudio` valida posiciones finitas que entren en un float de OpenAL, `0 < referenceDistance < maxDistance` y un
rolloff finito y no negativo; un rolloff de cero apaga la atenuación por distancia. El modelo de distancia del host
decide cómo estos parámetros atenúan el audio, y la API nunca toca el modelo de distancia global, el oyente ni la
velocidad de la fuente, así que `maxDistance` no es un radio de silencio universal bajo cualquier modelo de OpenAL.

### Sinks: pares estéreo y parlantes extra

Una sola decodificación alimenta todos los sinks de un motor espacial, así que una imagen estéreo o un parlante ubicado
en otro lado no cuestan una segunda descarga ni una segunda decodificación. Cada sink reproduce un `ALEngine.Mix` del
audio decodificado: `LEFT`, `RIGHT` o `MONO` (el promedio de los dos). Una fuente mono reproduce las mismas muestras en
cada mezcla, así que un par estéreo nunca se queda mudo con contenido mono.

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

- El sink primario es dueño de `player.audioSource()`. Maneja el reloj del contenido y vive tanto como el motor; su
  `release()` devuelve `false`. `player.sinks()` lista primero el primario, y tanto `sinks()` como `addSink(...)` dan
  una lista vacía o `null` sin un motor OpenAL espacial.
- Todos los sinks encolan las mismas muestras, y la reproducción, la pausa, el vaciado, la velocidad y el volumen corren
  como un solo lote en todos, así un par estéreo se mantiene alineado a la muestra. Sumar un sink durante la
  reproducción, o cambiar una mezcla con contenido estéreo, reconstruye todas las colas sobre la muestra del primario,
  lo que pausa los sinks durante más o menos una actualización del mezclador.
- Cada sink tiene su propio `spatialAudio(...)`: el adaptador de entorno recibe la fuente de ese sink en `process` y
  `reset`, y `sink.release()` lo resetea antes de borrar la fuente. Liberar el reproductor libera todos los sinks.
- Sumá, cambiá y liberá sinks en el executor de sonido del host con el contexto del motor activo, como cualquier otra
  actualización espacial. Sus consultas (`source()`, `mix()`, `spatialAudio()`, `released()`) no necesitan contexto.
- Un host puede adoptar la fuente de un sink en su propio sistema de sonido y escribir su ganancia, su pitch y su
  posición, pero nunca la puede reproducir, encolar, desencolar ni borrar: el motor es dueño de su transporte y sus
  buffers. Un sink nuevo arranca con la ganancia y el pitch actuales del motor.

### Procesadores de entorno

El último argumento de `SpatialAudio` es un `SpatialAudio.Environment` opcional que aplica tus propios efectos, como
oclusión o reverb, a cada fuente de OpenAL. Es la puerta para los mods de sonido espacial: escribí un adaptador chiquito
en tu mod que les pase cada fuente, y cargalo solo cuando ese mod esté presente.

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

- Mantené una única instancia estable del procesador entre actualizaciones, y llamá a `spatialAudio(...)` desde el
  executor de sonido del host con el contexto activo.
- Cada actualización restaura la posición original en el mundo y limpia los filtros y envíos auxiliares anteriores de la
  fuente antes de llamar a `process`, así que un procesador puede mover `AL_POSITION` y tiene que aplicar su entorno
  completo en cada llamada.
- Limitá la frecuencia de las actualizaciones en el host en vez de retornar antes de tiempo dentro del procesador, y
  repartí muchos reproductores entre varios ticks.
- El motor borra solo su propia fuente y sus buffers, nunca los filtros ni los slots de efectos del procesador.
- Si `process` o `reset` lanzan una excepción, los efectos de la fuente se limpian y la excepción se propaga; un `reset`
  que falla no puede impedir que la fuente se borre durante la liberación.
- `auxOnly = true` le pide al procesador solo la salida reflejada; no silencia el camino directo por sí solo, así que
  muteá el reproductor cuando necesites silencio estricto.
- El procesador solo corre durante tus actualizaciones explícitas, nunca desde el loop de decodificación o de
  reproducción de _FFmpeg_. El posicionamiento básico funciona sin EFX; un procesador que usa EFX necesita un
  dispositivo que lo exponga.

### Verificación

`SpatialAudioTest` cubre el rechazo de argumentos inválidos, las coordenadas y la atenuación reales de las fuentes
OpenAL, la restauración del origen en el callback, la limpieza de efectos, el manejo de excepciones, los contextos que
no coinciden y las llamadas tardías después de la liberación. También genera un WAV estéreo y lo reproduce con
`FFMediaPlayer`, verificando que la decodificación estéreo llegue a cada sink como PCM mono en buffers reales de OpenAL.
`ALSinkTest` cubre el conjunto de sinks, las mezclas en cada tipo de muestra, los controles en lote, la contrapresión,
los sinks que se suman sobre la muestra del primario y la recuperación de underruns. Los tests de dispositivo necesitan
un dispositivo de salida OpenAL, y los casos de decodificación también necesitan los nativos de _FFmpeg_.

## 3.5 REPRODUCCIÓN SINCRONIZADA

`PlayerAPI.serverPlayer()` arma un `ServerMediaPlayer`, un reloj sin contenido ni motores que corre en cualquiera de los
dos lados. Se encarga de la matemática del tiempo: el arranque, la pausa, el salto, la velocidad, la repetición y la
vuelta del loop o la transición a `ENDED` corren sobre el reloj del sistema, y cada cambio exitoso incrementa
`revision()`. El host se encarga de todo lo demás: quién puede manejar el reloj, cómo llegan sus snapshots a los
clientes y dónde se guarda su posición. Los motores y los reproductores no tienen constructores públicos: cada instancia
sale de `PlayerAPI`.

```java
ServerMediaPlayer clock = PlayerAPI.serverPlayer();
clock.syncDuration(durationMs);
clock.start();
// ON EVERY SERVER TICK: SEND clock.snapshot() WITH YOUR OWN PACKET WHEN clock.revision() MOVED
MediaPlayer player = PlayerAPI.player(mrl, gfxSupplier, sfxSupplier);
player.sync(snapshot); // ON THE CLIENT, FOR EVERY SNAPSHOT RECEIVED
```

Un reproductor al que le pasás un snapshot con `sync(PlayerState)` (o `sync(ByteBuffer)` para la forma codificada) sigue
al reloj desde ese momento. Cada 50 ms:

- Copia el estado del snapshot: arranque, pausa y stop. Un snapshot en `BUFFERING`, que solo trae uno armado a mano, se
  sostiene como una pausa.
- Adopta su repetición y su velocidad.
- Trae la reproducción de vuelta con un `seekQuick` de frecuencia limitada una vez que `drift()` supera `tolerance(ms)`
  (un segundo por defecto).

El último snapshot recibido siempre gana, así que mandalos en el orden en que los produjo el reloj. `authority()`
devuelve ese snapshot, `authorityTime()` extrapola dónde está el reloj ahora y `following()` indica si un reproductor
sigue a uno. La corrección nunca recorta la velocidad de reproducción; se saltea mientras el reproductor carga o hace
buffering, y toma el camino más corto alrededor del límite del loop en contenido que se repite.

Un control llamado sobre un reproductor que sigue al reloj se aplica en el acto y se deshace en el siguiente tick que no
coincida, así que mandá los controles del usuario al reloj con tus propios paquetes y dejá que el snapshot traiga el
resultado. Avanzar cuadro por cuadro se rechaza mientras sigue al reloj, y el volumen, el mute, el escalado y el audio
espacial siempre quedan locales.

El reloj mantiene su posición (cero después de `start()`) hasta que `syncDuration(ms)` o `live(true)` le dicen sobre qué
línea de tiempo corre. Reportá la duración una sola vez desde un cliente que abrió la fuente (el primer valor positivo
gana durante toda la vida del reloj, y los valores distintos que lleguen después se ignoran), y restaurá una posición
guardada con `syncTime(ms)` después de arrancar el reloj, ya que `start()` reinicia desde cero. `canSeek()` es false y
`seek(...)` devuelve `false` hasta que se conozca una duración, y siempre en una sesión en vivo. `release()` congela la
posición y deja el reloj en `STOPPED` con una revisión nueva, así que guardá y mandá ese último snapshot antes de
soltarlo, o los reproductores siguen extrapolando el anterior. Liberá cada reproductor cuando termine la sesión de su
host.

### Formato del snapshot

`MediaPlayer.PlayerState` es un registro fijo big-endian de 27 bytes (versión, revisión, estado, tiempo, duración,
velocidad, flags). `PlayerState.read(ByteBuffer)` consume solo esos bytes y deja los datos que siguen para tu
transporte; el orden de bytes del propio buffer no importa, y un payload rechazado deja la posición sin tocar. Verificá
en tu transporte quién mandó un snapshot: la librería nunca identifica a los pares.
