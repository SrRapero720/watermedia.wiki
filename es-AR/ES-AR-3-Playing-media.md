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

`player` devuelve null si la fuente todavía se resuelve, el índice no existe, falta el backend o la construcción lanza
una `Exception` (un `Error` sí se propaga). Mirá el estado del MRL antes de reintentar. Acá se vuelven a chequear las
listas de sitios, así que un link que ya rechacen deja su MRL en `BLOCKED`.

- Los suppliers corren solo cuando hace falta, y las imágenes nunca llaman al supplier de audio.
- Un supplier que devuelve null omite esa salida, como `() -> null` como motor gráfico para reproducir solo audio.
- Nunca compartas un motor entre reproductores.

`TxMediaPlayer` reproduce las imágenes y animaciones soportadas, `FFMediaPlayer` reproduce audio y video con _FFmpeg_, y
`ServerMediaPlayer` es un reloj de sincronización sin decodificación ni motores nativos.

Los tres reproductores comparten los controles: devuelven `true` si la llamada tuvo efecto y `false` si se rechazó (no
se puede ahora, ya se liberó o la velocidad está fuera de rango). Los ajustes de salida no devuelven nada.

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

Llamá a `speed(...)` con el contexto de audio activo: el reloj solo toma una velocidad que el motor de audio aceptó. Los
motores gráficos incluidos todavía no aceptan texturas comprimidas BC.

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

- Un listener corre en el hilo que provocó el cambio: un hilo de reproducción, el ticker de sincronización o, en
  imágenes, quien llame a `status()`, `time()` o `texture()`.
- Nunca corre con un lock del reproductor tomado, ni en un hilo al que `release()` está esperando. El `STOPPED` de
  `release()` llega cuando ya se liberó todo, motores incluidos.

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

`Status.allows(next)` dice si una pausa, reanudación, buffering, final, stop o falla pueden pasar directo a `next`.
Arrancar, saltar y reiniciar tienen sus propias reglas: `LOADING` termina cuando abre el pipeline (o al parar o fallar),
un salto en `ENDED` o `STOPPED` reinicia, y desde `STOPPED` no hay paso directo.

## 3.2 PISTAS DE AUDIO E IDIOMAS
Los videos doblados y los archivos con varios streams de audio suenan con su audio original (o el predeterminado del
archivo) salvo que pidas otro.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- Se elige en este orden: lo que pediste con `audioTrack(...)`, después `audioLanguage(...)`, después la original (o
  el stream predeterminado del archivo) y si no, el primero. `es-MX` elige primero `es-MX` y después `es-419`, `es` o
  `spa`. Sin `audioLanguage(...)` suena la original, nunca un doblaje automático.
- `audioTracks()` lista un `AudioTrack(track, stream, name, lang)` por stream: primero los del archivo principal y
  después los de cada pista separada. `track` es `AudioTrack.MAIN` o el índice de la pista separada, y `stream` es el
  índice de _FFmpeg_ adentro de ella.
- Una pista separada que todavía no sonó aparece como una entrada `provisional()` (`stream` es -1) con el nombre y el
  idioma de la plataforma, así listar no abre todos los doblajes. Cuando suena, la reemplazan sus streams reales. La
  lista es inmutable y se lee desde cualquier hilo.
- `audioTrack(track)` devuelve `true` si cambió la elección. Un reproductor en marcha reconstruye su pipeline en el
  tiempo actual (un stream en vivo salta a su borde), y la elección sobrevive a cambios de calidad y reinicios.
  `audioTrack()` devuelve lo que suena ahora. Los reproductores de imágenes, de servidor o sin motor de audio no listan
  nada.

## 3.3 ELEGIR MOTORES
Vulkan va primero y OpenGL sigue soportado. Qué backend usar lo decide tu capa de render.

| Fábrica | Obligación del host |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | El executor corre en el hilo del contexto OpenGL: bombealo en cada cuadro, y una vez más después de `release()`. Con los dos argumentos en null, el hilo que llama tiene que ser el dueño del contexto. Nunca muevas un motor entre contextos. |
| `PlayerAPI.vkEngine(context)` | Pasá un `VKContext` que viva más que el motor: tomá `queueLock()` en tus submits y presents, y corré los callbacks de `retire(...)` cuando terminen tus cuadros en vuelo (todos si se va el dispositivo). Para decodificar en la GPU, mirá [Decodificación con Vulkan](#decodificación-con-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Pintá la imagen publicada desde la UI de AWT/Swing; pasá el callback opcional al hilo de la UI según haga falta. |
| `PlayerAPI.jfxEngine(onFrame)` | Necesita un runtime de JavaFX 13+; enlazá la imagen del motor a tu UI. Sin él, la fábrica lanza `IllegalStateException` en vez de un error de linkeo. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captura los cuadros sin contexto gráfico, re útil para tests y para procesar imágenes. Como todo motor, solo existe en clientes; un servidor dedicado solo crea relojes `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | El contexto OpenAL tiene que estar activo en los hilos de audio. |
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

Los motores son sealed: vos ponés los contextos y los executors, no motores propios. Cada motor maneja sus texturas,
fuentes de audio y buffers.

Todos los motores siguen el mismo ciclo de vida:

- `release()` es idempotente, nunca tiene que correr a la vez que el reproductor que lo alimenta, y deja el motor
  inerte: `released()` es true y `texture()` devuelve 0.
- El reproductor revisa `supports(format, bits)` antes de subir y vuelve a BGRA de 8 bits cuando el motor rechaza un
  layout.
- Las subidas nunca lanzan excepciones: una falla del driver descarta el cuadro con un solo error en el log, y el último
  cuadro queda en pantalla.
- Los motores por software y headless exponen un centinela distinto de cero en vez de un handle de GPU, así que compará
  el handle solo contra 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` y `frameBytes` calculan el tamaño de cada plano de un motor,
  por ejemplo para saber cuánta memoria usa. Redondean para arriba como _FFmpeg_, así los tamaños impares no pierden
  croma.

Manejo del color:

- Los motores OpenGL y Vulkan convierten YUV con la matriz (BT.601, BT.709 o BT.2020), el rango y la posición de croma
  que declara cada video. Cuando no declara nada, adivinan como _mpv_: BT.601 para cuadros SD (de menos de 1280 píxeles
  de ancho y hasta 576 líneas de alto), y BT.709 para el resto.
- El HDR PQ y HLG se muestra como SDR, con los colores BT.2020 mapeados a BT.709 y las luces altas comprimidas para que
  un pico de 1000 nits llegue al blanco.
- Los motores de un mismo contexto o dispositivo comparten esa conversión, y se borra con el último. Liberá cada motor
  y dejá correr su limpieza (en el executor de OpenGL o en `VKContext.retire`) antes de destruir el contexto o el
  dispositivo.
- Los motores por software reciben BGRA que _FFmpeg_ convierte con la matriz y el rango declarados, sin tone mapping de
  HDR.

OpenAL necesita su contexto activo en cada hilo del reproductor, ticker de sincronización incluido. Java Sound no
necesita locks extra, y si un bloque de audio no entra en la línea, abre una más grande y descarta lo que quedaba en la
vieja.

> [!IMPORTANT]
> **OpenAL:** el audio de 4, 6, 7 y 8 canales necesita `AL_EXT_MCFORMATS` en un motor común (los motores espaciales
> mezclan todo a estéreo), las muestras float y double en mono y estéreo necesitan `AL_EXT_FLOAT32` y `AL_EXT_DOUBLE`
> (el float surround viene con `AL_EXT_MCFORMATS`), y un reloj que tenga en cuenta la latencia de salida del dispositivo
> necesita `AL_SOFT_source_latency`; sin eso, el audio se convierte a lo que el dispositivo reproduce. Los
> [procesadores de entorno](#procesadores-de-entorno) que usan EFX necesitan `ALC_EXT_EFX`.

La app independiente (abrir el JAR de WATERMeDIA) usa Vulkan salvo que elijas OpenGL, y si Vulkan no está, arranca en
OpenGL esa vez sin cambiar tu elección. `-Dwatermedia.engine=opengl` o `-Dwatermedia.engine=vulkan` fuerza el motor por
un solo inicio. Sus ajustes (motor, escala de la interfaz, efecto CRT y sonido de clic) se guardan en
`config/app.properties`.

### Decodificación con Vulkan
Por defecto `VKContext.deviceInfo()` devuelve null y el video se sube desde la RAM. Sobrescribilo con cómo creaste tu
dispositivo (la cadena de features de `vkCreateDevice`, que no podés liberar ni cambiar mientras viva el dispositivo,
las extensiones de instancia y de dispositivo habilitadas y las colas creadas por familia) y _FFmpeg_ decodifica H.264,
H.265 y AV1 con Vulkan Video, sin pasar por la RAM.

> [!IMPORTANT]
> La decodificación con Vulkan necesita:
> - Una instancia y un dispositivo Vulkan 1.3 con `timelineSemaphore` y `synchronization2` habilitados.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` y la extensión de decodificación de cada códec que quieras
>   acelerar: `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` o `VK_KHR_video_decode_av1`.
> - Colas libres en tu dispositivo, o las extensiones de memoria y semáforos externos para un gemelo, las dos opciones
>   explicadas abajo.
> - Nativos con Vulkan Video (`CodecsAPI.vulkanDecode()` devuelve true) y `codecs.ffmpeg.hardwareAccel` activado.

Entonces _FFmpeg_ decodifica en uno de dos lugares:

- **Tu dispositivo**, si tiene colas libres para _FFmpeg_: una de cómputo (que también acepte transferencias) distinta
  de `queue()` y una de decodificación de video, con `queue()` creada última en `queueFamily()`. _FFmpeg_ se queda con
  las demás colas de cada familia y les hace submit desde sus hilos, así que mientras existan reproductores no las
  toques ni llames a `vkDeviceWaitIdle`; esperá en tu cola (`vkQueueWaitIdle` con `queueLock()` tomado).
- **Un gemelo**, si tu dispositivo no tiene esas colas pero habilita `VK_KHR_external_memory_win32` y
  `VK_KHR_external_semaphore_win32` en Windows, o `VK_KHR_external_memory_fd` y `VK_KHR_external_semaphore_fd` en el
  resto. El motor crea un segundo dispositivo en la misma GPU, _FFmpeg_ decodifica ahí y cada imagen se importa a tu
  dispositivo. Tus colas siguen siendo tuyas.

En los dos casos, liberá cada reproductor antes de destruir el dispositivo o su instancia.

> [!IMPORTANT]
> Los videos 4:2:2, 4:4:4 y de 12 bits solo se decodifican en la GPU con _libplacebo_, que convierte cada layout
> decodificado en RGBA SDR (con tone mapping del HDR). Necesita `hostQueryReset`, `runtimeDescriptorArray`,
> `shaderStorageImageArrayNonUniformIndexing` y `maintenance4` en el dispositivo que decodifica y, en tu propio
> dispositivo, una segunda cola en `queueFamily()`; un gemelo habilita esas features por su cuenta cuando la GPU las
> tiene. Sin _libplacebo_, solo los streams 4:2:0 (de 8 y 10 bits) se decodifican en la GPU, y el motor los convierte
> con sus propios shaders.

## 3.4 AUDIO ESPACIAL
Creá el motor con `PlayerAPI.alEngine(true)` antes de armar el reproductor; el modo espacial queda fijo de por vida. El
audio estéreo y surround se mezcla a estéreo (el mono sigue mono) y suena por sinks, que son fuentes mono posicionales.
El `alEngine()` común reproduce todo en una sola fuente sin posición, y Java Sound no tiene audio espacial (devuelve
`false`).

El motor arranca con un sink primario en `Mix.MONO`, sin posición. Pasale un `SpatialAudio` para ubicarlo en el mundo,
o `null` para volver a la reproducción común, sin posición ni efectos. El volumen, el mute, la velocidad, la pausa y
`sync` llegan a todos los sinks.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Creá, actualizá y liberá el motor en el executor de sonido del host, con su contexto OpenAL activo. El dispositivo, el
contexto y el oyente son tuyos y tienen que vivir más que los reproductores que los usan.

- `FFMediaPlayer` usa hilos propios, así que el contexto tiene que ser el activo de todo el proceso. Los hosts que lo
  activan solo por hilo (thread-local) no están soportados.
- El motor rechaza un contexto distinto o ausente, y nunca cambia ni recrea el tuyo.
- Liberá los reproductores antes de recargar un dispositivo, y después creá motores nuevos en el contexto nuevo.
- `FFMediaPlayer.release()` frena su pipeline y espera a su hilo antes de borrar la fuente: llamalo antes de destruir
  el contexto, nunca desde un callback de ese pipeline.

`SpatialAudio` rechaza posiciones que no entran en un float de OpenAL, cualquier cosa fuera de
`0 < referenceDistance < maxDistance` y un rolloff negativo (0 apaga la atenuación). Cómo se atenúa lo decide el modelo
de distancia de tu host; la API nunca lo toca, ni al oyente ni a la velocidad de la fuente, así que `maxDistance` no
siempre significa silencio.

### Sinks: pares estéreo y parlantes extra
Una sola decodificación alimenta todos los sinks, así un par estéreo o un parlante extra no cuestan otra descarga ni
otra decodificación. Cada sink reproduce un `ALEngine.Mix`: `LEFT`, `RIGHT` o `MONO` (el promedio). Con contenido mono
todas las mezclas suenan igual, así un par estéreo nunca queda mudo.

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

- El sink primario es dueño de `player.audioSource()`, maneja el reloj y vive lo mismo que el motor (su `release()`
  devuelve `false`). `player.sinks()` lista primero el primario; sin un motor OpenAL espacial, `sinks()` da una lista
  vacía y `addSink(...)` da `null`.
- Todos los sinks encolan las mismas muestras y se controlan juntos, así un par estéreo queda alineado a la muestra.
  Sumar un sink durante la reproducción, o cambiar una mezcla con contenido estéreo, realinea las colas con el
  primario, con una pausa cortita.
- Cada sink tiene su propio `spatialAudio(...)`: el adaptador de entorno recibe la fuente de ese sink, y
  `sink.release()` lo resetea antes de borrar la fuente. Liberar el reproductor libera todos los sinks.
- Sumá, cambiá y liberá sinks en el executor de sonido con el contexto activo; sus consultas (`source()`, `mix()`,
  `spatialAudio()`, `released()`) no lo necesitan.
- Un host puede usar la fuente de un sink en su sistema de sonido y cambiar su ganancia, su pitch y su posición, pero
  nunca reproducirla, encolarla, desencolarla ni borrarla. Un sink nuevo arranca con la ganancia y el pitch del motor.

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
- Antes de cada `process` se restaura la posición y se limpian los filtros y envíos de la fuente, así que podés mover
  `AL_POSITION`, pero tenés que aplicar el entorno completo en cada llamada.
- Limitá la frecuencia de las actualizaciones en el host (no cortando antes dentro del procesador) y repartí muchos
  reproductores entre varios ticks.
- El motor borra solo su fuente y sus buffers, nunca los filtros ni los slots de efectos del procesador.
- Si `process` o `reset` lanzan una excepción, se limpian los efectos y la excepción sigue; un `reset` que falla no
  impide borrar la fuente al liberar.
- `auxOnly = true` pide solo la salida reflejada, pero no silencia el camino directo: muteá el reproductor si necesitás
  silencio total.
- El procesador solo corre en tus actualizaciones, nunca desde la decodificación. El posicionamiento básico no necesita
  EFX; un procesador con EFX necesita un dispositivo que lo tenga.

### Verificación
`SpatialAudioTest` y `ALSinkTest` prueban el audio espacial y los sinks contra OpenAL real: argumentos, atenuación,
entornos, excepciones, contextos, mezclas y underruns. Necesitan un dispositivo de salida OpenAL, y los casos de
decodificación también los nativos de _FFmpeg_.

## 3.5 REPRODUCCIÓN SINCRONIZADA
`PlayerAPI.serverPlayer()` arma un `ServerMediaPlayer`, un reloj sin contenido ni motores que corre en los dos lados.
Lleva la cuenta del tiempo (arranque, pausa, salto, velocidad, repetición y final) y cada cambio sube `revision()`. Lo
demás es tuyo: quién maneja el reloj, cómo llegan los snapshots a los clientes y dónde guardás la posición.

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
- Corrige con un `seekQuick` (con límite de frecuencia) cuando `drift()` pasa `tolerance(ms)` (un segundo por defecto).

Siempre gana el último snapshot recibido, así que mandalos en orden. `authority()` devuelve ese snapshot,
`authorityTime()` estima dónde está el reloj ahora y `following()` dice si el reproductor sigue a uno. La corrección
nunca toca la velocidad, se saltea mientras carga o hace buffering, y en contenido que se repite toma el camino más
corto por el loop.

Un control sobre un reproductor que sigue al reloj se deshace en el siguiente tick, así que mandá los controles del
usuario al reloj con tus paquetes y dejá que el snapshot traiga el resultado. Avanzar cuadro por cuadro se rechaza, y el
volumen, el mute, el escalado y el audio espacial siempre quedan locales.

El reloj se queda en su posición (cero después de `start()`) hasta que `syncDuration(ms)` o `live(true)` le dicen qué
está reproduciendo. Mandá la duración una vez desde un cliente que abrió la fuente (gana el primer valor positivo), y
restaurá una posición guardada con `syncTime(ms)` después de `start()`, que arranca de cero. Sin duración, o en vivo,
no se puede saltar (`canSeek()` es false). `release()` congela la posición y lo deja en `STOPPED`: mandá ese último
snapshot antes de soltarlo, o los clientes siguen con el anterior. Liberá cada reproductor cuando termine su sesión.

### Formato del snapshot
`MediaPlayer.PlayerState` es un registro big-endian fijo de 27 bytes (versión, revisión, estado, tiempo, duración,
velocidad, flags). `PlayerState.read(ByteBuffer)` lee solo esos bytes, sin importar el orden del buffer, y deja el
resto para tu transporte; si rechaza un snapshot, la posición del buffer no se mueve. Verificá vos quién mandó cada
snapshot: la librería no identifica a nadie.
