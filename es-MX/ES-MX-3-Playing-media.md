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

`player` devuelve null cuando la fuente sigue resolviéndose, el índice no existe, falta el backend o la construcción
lanza una `Exception` (un `Error` sí se propaga). Revisa el estado del MRL antes de reintentar. Aquí se vuelven a
comprobar las listas de sitios, así que un enlace que ya rechacen deja su MRL en `BLOCKED`.

- Los proveedores sólo corren cuando hacen falta, y las imágenes nunca llaman al proveedor de audio.
- Un proveedor que devuelve null omite esa salida, como `() -> null` de motor gráfico para reproducir sólo audio.
- Nunca compartas un motor entre reproductores.

`TxMediaPlayer` reproduce imágenes y animaciones compatibles, `FFMediaPlayer` reproduce audio y video con _FFmpeg_, y
`ServerMediaPlayer` es un reloj de sincronización sin decodificación ni motores nativos.

Los tres reproductores comparten los controles: devuelven `true` cuando la llamada tuvo efecto y `false` cuando se
rechazó (no se puede en ese momento, ya se liberó o la velocidad está fuera de rango). Los ajustes de salida no
devuelven nada.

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

Llama a `speed(...)` con el contexto de audio activo: el reloj sólo toma una velocidad que el motor de audio aceptó.
Los motores gráficos integrados todavía no aceptan texturas BC comprimidas.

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

- Un listener corre en el hilo que causó el cambio: un hilo de reproducción, el ticker de sincronización o, en las
  imágenes, quien llame a `status()`, `time()` o `texture()`.
- Nunca corre mientras un candado del reproductor está tomado, ni en un hilo al que `release()` está esperando.
  El `STOPPED` de `release()` llega cuando todo ya se liberó, motores incluidos.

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

`Status.allows(next)` dice si una pausa, reanudación, almacenamiento en búfer, final, detención o falla puede pasar
directo a `next`. Arrancar, hacer seek y reiniciar siguen sus propias reglas: `LOADING` termina cuando se abre la
tubería (o con una detención o falla), un seek en `ENDED` o `STOPPED` lo reinicia,
y `STOPPED` no tiene movimiento directo.

## 3.2 PISTAS DE AUDIO E IDIOMAS
Los videos doblados y los archivos con varios streams de audio reproducen su audio original (o el predeterminado del
archivo) a menos que pidas otro.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- El orden de elección es: lo que pediste con `audioTrack(...)`, luego `audioLanguage(...)`, luego el original (o el
  stream predeterminado del archivo) y, si no, el primero. `es-MX` elige primero `es-MX` y luego `es-419`, `es`
  o `spa`. Sin `audioLanguage(...)` suena el original, nunca un doblaje automático.
- `audioTracks()` lista un `AudioTrack(track, stream, name, lang)` por stream: primero los del archivo principal
  y luego los de cada pista separada. `track` es `AudioTrack.MAIN` o el índice de la pista separada,
  y `stream` es el índice de _FFmpeg_ dentro de ella.
- Una pista separada que todavía no ha sonado aparece como una sola entrada `provisional()` (`stream` vale -1) con el
  nombre y el idioma de la plataforma, así que listar no abre todos los doblajes. Cuando suena,
  sus streams reales la reemplazan. La lista es inmutable y cualquier hilo puede leerla.
- `audioTrack(track)` devuelve `true` cuando la elección cambió. Un reproductor que corre reconstruye su tubería en el
  tiempo actual (una transmisión en vivo salta a su borde en vivo), y la elección sobrevive a los cambios de
  calidad y a los reinicios. `audioTrack()` devuelve lo que suena ahora. Los reproductores de imágenes,
  de servidor y sin audio no listan nada.

## 3.3 ELEGIR MOTORES
Vulkan va primero y OpenGL sigue soportado. Qué backend usar lo decide tu capa de renderizado.

| Fábrica | Obligación del host |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | El ejecutor corre en el hilo del contexto OpenGL: ejecuta sus tareas en cada cuadro, y una vez más después de `release()`. Con ambos argumentos en null, el hilo que llama debe ser dueño del contexto. Nunca muevas un motor entre contextos. |
| `PlayerAPI.vkEngine(context)` | Pasa un `VKContext` que sobreviva al motor: toma `queueLock()` alrededor de tus submits y presents, y corre los callbacks de `retire(...)` cuando terminen tus cuadros en curso (todos si el dispositivo desaparece). Para decodificar en la GPU, mira [Decodificación con Vulkan](#decodificación-con-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Dibuja la imagen publicada desde la interfaz AWT/Swing; pasa el callback opcional al hilo de interfaz cuando haga falta. |
| `PlayerAPI.jfxEngine(onFrame)` | Necesita un runtime de JavaFX 13+; enlaza la imagen del motor con tu interfaz. Sin él, la fábrica lanza `IllegalStateException` en lugar de un error de enlace. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captura cuadros sin contexto gráfico, útil para pruebas y procesamiento de imágenes. Como todo motor, sólo existe en clientes; un servidor dedicado sólo crea relojes `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | El contexto OpenAL debe estar activo en los hilos de audio. |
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

Los motores son sellados: tú pones los contextos y los ejecutores, no motores propios. Cada motor administra sus
texturas, fuentes de audio y búferes.

Todo motor sigue el mismo ciclo de vida:

- `release()` es idempotente, nunca debe correr al mismo tiempo que el reproductor que lo alimenta, y deja el motor
  inerte: `released()` es verdadero y `texture()` devuelve 0.
- El reproductor revisa `supports(format, bits)` antes de subir y cae a BGRA de 8 bits cuando el motor rechaza una
  disposición.
- Las subidas nunca lanzan excepciones: una falla del controlador descarta el cuadro con un solo error en el log, y el
  último cuadro se queda en pantalla.
- Los motores de software y headless exponen un centinela distinto de cero en lugar de un identificador de GPU, así que
  compara el identificador sólo contra 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` y `frameBytes` dan el tamaño de cada plano de un motor, por
  ejemplo para saber cuánta memoria usa. Redondean hacia arriba como _FFmpeg_,
  así que los tamaños impares no pierden croma.

Manejo del color:

- Los motores OpenGL y Vulkan convierten el YUV con la matriz (BT.601, BT.709 o BT.2020), el rango y la posición del
  croma que declara cada video. Cuando no declara nada, lo deducen como _mpv_: BT.601 para cuadros SD (de menos de 1280
  píxeles de ancho y hasta 576 líneas de alto), BT.709 en los demás.
- El HDR en PQ y HLG se muestra como SDR, con los colores de BT.2020 llevados a BT.709 y las luces altas comprimidas
  para que un pico de 1000 nits llegue al blanco.
- Los motores de un mismo contexto o dispositivo comparten esa conversión, y desaparece con el último. Libera todos
  los motores y deja correr su limpieza (en el ejecutor de OpenGL o en `VKContext.retire`) antes de destruir
  el contexto o el dispositivo.
- Los motores de software reciben BGRA que _FFmpeg_ convierte con la matriz y el rango declarados, sin mapeo de tonos
  HDR.

OpenAL necesita su contexto activo en cada hilo del reproductor, incluido el ticker de sincronización. Java Sound no
necesita candados extra, y cuando un bloque de audio no cabe en la línea, abre una más ancha
y descarta lo que la vieja aún tenía.

> [!IMPORTANT]
> **OpenAL:** el audio de 4, 6, 7 y 8 canales necesita `AL_EXT_MCFORMATS` en un motor normal (los motores espaciales
> llevan todo a estéreo), las muestras float y double en mono y estéreo necesitan `AL_EXT_FLOAT32` y `AL_EXT_DOUBLE` (el
> float envolvente viene con `AL_EXT_MCFORMATS`), y un reloj que tome en cuenta la latencia de salida del dispositivo
> necesita `AL_SOFT_source_latency`; sin ellas, el audio se convierte a lo que el dispositivo reproduce. Los
> [procesadores de entorno](#procesadores-de-entorno) que usan EFX necesitan `ALC_EXT_EFX`.

La app independiente (al abrir el JAR de WATERMeDIA) usa Vulkan salvo que elijas OpenGL, y cuando no hay Vulkan,
esa vez arranca en OpenGL sin cambiar tu elección. `-Dwatermedia.engine=opengl` o `-Dwatermedia.engine=vulkan`
fuerza el motor para un solo inicio. Sus ajustes (motor, escala de la interfaz, efecto CRT y sonido de clic) se
guardan en `config/app.properties`.

### Decodificación con Vulkan
Por defecto, `VKContext.deviceInfo()` devuelve null y el video se sube desde la RAM. Sobrescríbelo con la forma en
que creaste tu dispositivo (la cadena de features que le diste a `vkCreateDevice`, que no puedes liberar ni cambiar
mientras viva el dispositivo, las extensiones de instancia y de dispositivo activadas y las colas creadas por
familia) y _FFmpeg_ decodifica H.264, H.265 y AV1 con Vulkan Video, sin pasar por la RAM.

> [!IMPORTANT]
> La decodificación con Vulkan necesita:
> - Una instancia y un dispositivo Vulkan 1.3 con `timelineSemaphore` y `synchronization2` activados.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` y la extensión de decodificación de cada códec que quieras
>   acelerar: `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` o `VK_KHR_video_decode_av1`.
> - Colas de sobra en tu dispositivo, o las extensiones de memoria y semáforos externos para un gemelo; ambas opciones
>   se describen abajo.
> - Nativos con Vulkan Video (`CodecsAPI.vulkanDecode()` devuelve true) y `codecs.ffmpeg.hardwareAccel` activado.

Entonces _FFmpeg_ decodifica en uno de dos lugares:

- **Tu dispositivo**, cuando tiene colas de sobra para _FFmpeg_: una de cómputo (que también acepta transferencias)
  distinta de `queue()` y una de decodificación de video, con `queue()` creada al final en `queueFamily()`. _FFmpeg_
  toma todas las demás colas de cada familia y les envía trabajo desde sus hilos, así que mientras haya
  reproductores no las toques ni llames a `vkDeviceWaitIdle`; espera a tu cola (`vkQueueWaitIdle` bajo `queueLock()`).
- **Un gemelo**, cuando tu dispositivo no tiene esas colas pero activa `VK_KHR_external_memory_win32` y
  `VK_KHR_external_semaphore_win32` en Windows, o `VK_KHR_external_memory_fd` y `VK_KHR_external_semaphore_fd` en los
  demás. El motor crea un segundo dispositivo en la misma GPU, _FFmpeg_ decodifica ahí y cada imagen se importa a tu
  dispositivo. Tus colas siguen siendo sólo tuyas.

De cualquier forma, libera todos los reproductores antes de destruir el dispositivo o su instancia.

> [!IMPORTANT]
> Los videos 4:2:2, 4:4:4 y de 12 bits sólo se decodifican en la GPU con _libplacebo_, que convierte cualquier
> disposición decodificada a RGBA en SDR (con mapeo de tonos del HDR). Necesita `hostQueryReset`,
> `runtimeDescriptorArray`, `shaderStorageImageArrayNonUniformIndexing` y `maintenance4` en el dispositivo que
> decodifica y, en tu propio dispositivo, una segunda cola en `queueFamily()`; un gemelo activa esas features por su
> cuenta cuando la GPU las tiene. Sin _libplacebo_, sólo los streams 4:2:0 (de 8 y 10 bits) se decodifican en la GPU, y
> el motor los convierte con sus propios shaders.

## 3.4 AUDIO ESPACIAL
Crea el motor con `PlayerAPI.alEngine(true)` antes de construir el reproductor; el modo espacial queda fijo de por
vida. El audio estéreo y envolvente se mezcla a estéreo (el mono sigue en mono) y suena con sinks, que son
fuentes mono posicionales. El `alEngine()` normal reproduce todo en una sola fuente sin posición, y Java Sound no
tiene audio espacial (devuelve `false`).

El motor arranca con un solo sink primario en `Mix.MONO`, sin posición. Pasa un `SpatialAudio` para ubicarlo en el
mundo, o `null` para volver a la reproducción normal, sin posición ni efectos. El volumen, el silenciado,
la velocidad, la pausa y `sync` llegan a todos los sinks.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Crea, actualiza y libera el motor en el ejecutor de sonido del host, con su contexto OpenAL activo. El dispositivo,
el contexto y el oyente son tuyos, y deben sobrevivir a los reproductores que los usan.

- `FFMediaPlayer` usa sus propios hilos, así que el contexto debe estar activo para todo el proceso. No se admiten
  hosts que lo activen sólo por hilo (thread-local).
- El motor rechaza un contexto distinto o ausente, y nunca cambia ni recrea el tuyo.
- Libera los reproductores antes de recargar el dispositivo y luego crea motores nuevos en el contexto nuevo.
- `FFMediaPlayer.release()` detiene su tubería y espera a que termine antes de borrar la fuente: llámalo antes de
  destruir el contexto, nunca desde un callback de esa tubería.

`SpatialAudio` rechaza posiciones que no quepan en un float de OpenAL, cualquier cosa que no cumpla
`0 < referenceDistance < maxDistance` y un rolloff negativo (0 apaga la atenuación). Cómo atenúa depende del
modelo de distancia de tu host; la API nunca toca ese modelo, el oyente ni la velocidad de la fuente, así que
`maxDistance` no siempre significa silencio.

### Sinks: pares estéreo y bocinas extra
Una sola decodificación alimenta todos los sinks, así que un par estéreo o una bocina extra no cuestan una segunda
descarga ni decodificación. Cada sink reproduce una `ALEngine.Mix`: `LEFT`, `RIGHT` o `MONO` (el promedio). Con
contenido mono todas las mezclas suenan igual, así que un par estéreo nunca se queda callado.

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

- El sink primario es dueño de `player.audioSource()`, lleva el reloj y vive lo mismo que el motor (su `release()`
  devuelve `false`). `player.sinks()` lista primero al primario; sin un motor OpenAL espacial, `sinks()` da
  una lista vacía y `addSink(...)` da `null`.
- Todos los sinks encolan las mismas muestras y se controlan juntos, así que un par estéreo queda alineado
  muestra por muestra. Agregar un sink durante la reproducción, o cambiar una mezcla en contenido estéreo, realinea
  las colas con el primario, con una pausa mínima.
- Cada sink tiene su propio `spatialAudio(...)`: el adaptador de entorno recibe la fuente de ese sink, y
  `sink.release()` lo reinicia antes de borrar la fuente. Liberar el reproductor libera todos los sinks.
- Agrega, cambia y libera sinks en el ejecutor de sonido con el contexto activo; sus consultas (`source()`, `mix()`,
  `spatialAudio()`, `released()`) no lo necesitan.
- Un host puede usar la fuente de un sink en su sistema de sonido y cambiar su ganancia, tono y posición, pero nunca
  reproducirla, encolarla, desencolarla ni borrarla. Un sink nuevo arranca con la ganancia y el tono del motor.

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
- Antes de cada `process` se restaura la posición y se limpian los filtros y envíos de la fuente, así que
  puedes mover `AL_POSITION`, pero debes aplicar el entorno completo en cada llamada.
- Limita la frecuencia de las actualizaciones en el host (no saliendo antes dentro del procesador) y reparte muchos
  reproductores entre varios ticks.
- El motor borra sólo su fuente y sus búferes, nunca los filtros ni las ranuras de efectos del procesador.
- Si `process` o `reset` lanzan una excepción, los efectos se limpian y la excepción se propaga; un `reset` que
  falla no impide que se borre la fuente al liberar.
- `auxOnly = true` pide una salida sólo de reflexiones, pero no silencia la ruta directa: silencia el reproductor
  cuando necesites silencio total.
- El procesador sólo corre en tus actualizaciones, nunca desde la decodificación. El posicionamiento básico
  no necesita EFX; un procesador que use EFX necesita un dispositivo que lo tenga.

### Verificación
`SpatialAudioTest` y `ALSinkTest` prueban el audio espacial y los sinks contra OpenAL real: argumentos, atenuación,
entornos, excepciones, contextos, mezclas y vaciados de búfer. Necesitan un dispositivo de salida OpenAL,
y los casos de decodificación también necesitan los nativos de _FFmpeg_.

## 3.5 REPRODUCCIÓN SINCRONIZADA
`PlayerAPI.serverPlayer()` construye un `ServerMediaPlayer`, un reloj sin contenido ni motores que corre en ambos
lados. Lleva la cuenta del tiempo (arranque, pausa, seek, velocidad, repetición y final) y cada cambio incrementa
`revision()`. Lo demás es tuyo: quién maneja el reloj, cómo llegan las instantáneas a los clientes
y dónde guardas la posición.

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
- Corrige con un `seekQuick` (limitado en frecuencia) cuando `drift()` supera `tolerance(ms)`
  (un segundo por defecto).

La última instantánea recibida siempre gana, así que envíalas en orden. `authority()` devuelve esa instantánea,
`authorityTime()` estima dónde va el reloj ahora y `following()` dice si el reproductor sigue a uno.
La corrección nunca toca la velocidad, se omite mientras carga o almacena en búfer, y en contenido que se repite
toma el camino corto alrededor del ciclo.

Un control sobre un reproductor que sigue al reloj se deshace en el siguiente tick, así que manda los controles del
usuario al reloj con tus paquetes y deja que la instantánea traiga el resultado. El avance por cuadros se rechaza,
y el volumen, el silenciado, el escalado y el audio espacial siempre se quedan locales.

El reloj mantiene su posición (cero después de `start()`) hasta que `syncDuration(ms)` o `live(true)`
le dicen qué se reproduce. Envía la duración una vez desde un cliente que abrió la fuente (el primer valor positivo
gana), y restaura una posición guardada con `syncTime(ms)` después de `start()`, que arranca desde cero. Sin
duración, o en vivo, no se puede hacer seek (`canSeek()` es falso). `release()` congela la posición y lo deja en
`STOPPED`: envía esa última instantánea antes de soltarlo, o los clientes se quedan con la anterior. Libera cada
reproductor cuando termine su sesión.

### Formato de la instantánea
`MediaPlayer.PlayerState` es un record fijo de 27 bytes en big-endian (versión, revisión, estado, tiempo, duración,
velocidad, banderas). `PlayerState.read(ByteBuffer)` lee sólo esos bytes, sin importar el orden del búfer, y deja el
resto para tu transporte; cuando rechaza una instantánea, la posición del búfer no se mueve. Revisa tú mismo
quién envió cada instantánea: la biblioteca no identifica a nadie.
