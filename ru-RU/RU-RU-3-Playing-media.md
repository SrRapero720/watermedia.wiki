# 3. ВОСПРОИЗВЕДЕНИЕ МЕДИА

> [!NOTE]
> Настраивается: `player.defaultQuality`, `player.cacheBudget`, `player.watertx.cache` и
> `player.watertx.texturesBudget`. Смотрите их комментарии в `config/watermedia.toml`.

## 3.1 СОЗДАНИЕ ПЛЕЕРА И УПРАВЛЕНИЕ ИМ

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

`player` возвращает null, если источник ещё разрешается, индекс неверный, нужный бэкенд недоступен или конструирование
бросает `Exception`; `Error` пробрасывается дальше. Проверьте статус MRL, прежде чем решать, повторять ли попытку.

- Поставщики вызываются только при необходимости, а изображения никогда не вызывают аудиопоставщик.
- Поставщик, возвращающий null, отключает этот вывод, например `() -> null` в качестве графического движка для
  воспроизведения только звука.
- Никогда не делите один движок между плеерами.

`TxMediaPlayer` воспроизводит поддерживаемые изображения и анимации, `FFMediaPlayer` воспроизводит аудио и видео через
_FFmpeg_, а `ServerMediaPlayer` представляет собой часы синхронизации без декодирования и нативных движков.

У всех трёх плееров одинаковые методы управления. Методы управления воспроизведением возвращают `true`, когда вызов
сработал, и `false`, когда он был отклонён: сейчас это невозможно, плеер уже прошёл `release()` или скорость вне
диапазона; настройки вывода ничего не возвращают.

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

Вызывайте `speed(...)` там, где аудиоконтекст текущий: часы плеера следуют только той скорости, которую принял
аудиодвижок. Масштабирование и уровень детализации работают на поддерживаемых раскладках пикселей, а встроенные
графические движки пока не принимают сжатые текстуры BC.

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

- Слушатель выполняется в том потоке, который вызвал изменение: в потоке воспроизведения, в общем тикере синхронизации
  или в потоке, вызвавшем `status()`, `time()` или `texture()` у плееров изображений, чьи часы определяют конец лениво.
- Он никогда не выполняется, пока плеер держит одну из своих блокировок, и не выполняется в потоке воспроизведения,
  которого ждёт `release()`. `release()` доставляет свой `STOPPED`, когда завершится и движки будут освобождены, поэтому
  к моменту этого колбэка у плеера уже ничего не остаётся в ожидании.

| Состояние плеера | Значение |
| --- | --- |
| `WAITING` | Создан и ждёт условий для запуска. |
| `LOADING` | Загружает или подготавливает медиа. |
| `BUFFERING` | Ждёт достаточного количества данных, чтобы продолжить. |
| `PLAYING` | Воспроизводит медиа. |
| `PAUSED` | На паузе и готов продолжить. |
| `STOPPED` | Остановлен и готов начать с начала. |
| `ENDED` | Дошёл до конца медиа. |
| `ERROR` | Воспроизведение столкнулось с ошибкой. |

`Status.allows(next)` сообщает, может ли пауза, продолжение, буферизация, завершение, остановка или ошибка перевести
статус прямо в `next`. Запуск, перемотка и перезапуск идут своими путями: плеер выходит из `LOADING` только когда
открывается его пайплайн (или когда он останавливается или падает), перемотка в `ENDED` или `STOPPED` перезапускает его,
а `STOPPED` не допускает прямых переходов.

## 3.2 АУДИОДОРОЖКИ И ЯЗЫКИ

Дублированные видео и файлы с несколькими аудиопотоками воспроизводят оригинальный звук (или звук по умолчанию), если вы
не попросите другое. Платформы перечисляют отдельные аудиодорожки источника, начиная с оригинальной, а внутри файла или
HLS-потока побеждает аудиопоток, помеченный как поток по умолчанию.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- Порядок выбора такой: ваш выбор через `audioTrack(...)`, затем `audioLanguage(...)`, затем оригинал (первая отдельная
  дорожка) или, если отдельных дорожек нет, аудиопоток файла по умолчанию, затем первый. Языковой тег сначала совпадает
  с таким же тегом, затем с тем же языком, поэтому `es-MX` возьмёт `es-419`, `es` или `spa`, который содержится в файле.
  Автоматического языка нет: без `audioLanguage(...)` играет оригинал, а не автоматический дубляж.
- `audioTracks()` перечисляет по одному `AudioTrack(track, stream, name, lang)` на каждый аудиопоток: сначала потоки
  основного входа, затем каждой отдельной дорожки из `source().audioTracks()`. `track` равен `AudioTrack.MAIN` или
  индексу отдельной дорожки, а `stream` является индексом потока _FFmpeg_ внутри неё.
- Отдельная дорожка, которая ещё не воспроизводилась, показывается как одна запись `provisional()` (`stream` равен -1),
  собранная из названия и языка платформы, поэтому получение списка никогда не открывает все дубляжи заранее. Как только
  она заиграет, её место займут реальные аудиопотоки. Список представляет собой неизменяемый снимок, который можно
  читать из любого потока.
- `audioTrack(track)` возвращает `true`, если выбор изменился. Работающий плеер перестраивает свой пайплайн на текущем
  времени (прямой эфир перезапускается с самого свежего момента), а выбор сохраняется при смене качества и перезапусках.
  `audioTrack()` возвращает то, что играет сейчас. Плееры изображений и серверные плееры, а также плееры без аудиодвижка
  ничего не перечисляют.

## 3.3 ВЫБОР ДВИЖКОВ

Разработка под Vulkan идёт в первую очередь; OpenGL остаётся поддерживаемым как второстепенный бэкенд. Решения о бэкенде
принимаются в вашем слое рендеринга.

| Фабрика | Обязательства хоста |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | Исполнитель выполняет задачи в потоке, который владеет контекстом OpenGL, и вы продолжаете выполнять его задачи каждый кадр, пока воспроизведение или освобождение могут его ждать, а также ещё раз после `release()`. Если оба аргумента null, контекстом должен владеть вызывающий поток. Никогда не переносите движок между контекстами. |
| `PlayerAPI.vkEngine(context)` | Предоставьте `VKContext`, чьи объекты Vulkan и механизм освобождения (retirement) живут дольше движка: держите `queueLock()` вокруг своих собственных submit и present и выполняйте колбэки `retire(...)`, когда завершатся ваши кадры в полёте (все сразу, когда устройство уходит). Чтобы декодировать видео на GPU, см. [Декодирование через Vulkan](#декодирование-через-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Рисуйте опубликованное изображение из UI на AWT/Swing; при необходимости перенаправляйте необязательный колбэк в поток UI. |
| `PlayerAPI.jfxEngine(onFrame)` | Нужна среда выполнения JavaFX 13+; привяжите изображение движка к своему UI. Без неё фабрика бросает `IllegalStateException` вместо ошибки линковки. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Захватывает загруженные кадры без графического контекста, удобно для тестов и обработки изображений. Как и любой движок и медиаплеер, существует только на клиенте; выделенный сервер может создавать только часы `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | Контекст OpenAL уже текущий и остаётся действительным в потоках, которые работают со звуком. |
| `PlayerAPI.alEngine(true)` | Тот же контракт OpenAL, воспроизведение через позиционные моно-синки (стереопары и дополнительные динамики). |
| `PlayerAPI.jsEngine()` | Устройство и линия Java Sound доступны; без позиционного звука. |

> [!IMPORTANT]
> **OpenGL:** для конвертации YUV и видео в оттенках серого на GPU нужен OpenGL 3.2 core (GLSL 150); без него кадры
> конвертируются в BGRA на CPU. Для загрузки прямо из потока декодирования нужен OpenGL 4.4 или `ARB_buffer_storage`;
> более старые драйверы загружают кадры в потоке рендеринга через два пиксельных буфера.

> [!IMPORTANT]
> **Vulkan:** `queue()` должна принимать задачи compute и transfer.
> - **Zero copy:** декодированные плоскости попадают на GPU без копирования на CPU, если устройство включает
>   `VK_EXT_external_memory_host` (`hostImportSupported()` возвращает true) и буфер плоскости выровнен по
>   `minImportedHostPointerAlignment()`; иначе плоскость копируется через staging-буфер.
> - **Аппаратная конвертация YUV:** 8-битные SDR-кадры NV12 и YUV 4:2:0, 4:2:2 и 4:4:4 с чётными размерами и без
>   основных цветов BT.2020 конвертируются аппаратно в сэмплере, если устройство включает `samplerYcbcrConversion`
>   (Vulkan 1.1, `ycbcrSampler()` возвращает true); все остальные раскладки используют вычислительный проход (compute
>   pass).
> - **Раскладки:** помимо 8-битных BGRA, RGBA, YUYV и UYVY, раскладке нужны форматы плоскостей с поддержкой
>   сэмплирования, линейной фильтрации и записи через transfer, иначе она откатывается на BGRA. RGB откатывается всегда.
> - **Декодирование на GPU:** см. [Декодирование через Vulkan](#декодирование-через-vulkan).

Базовые классы движков запечатаны (sealed): ваша интеграция предоставляет контексты хоста и исполнители, а не
собственные реализации движков. Движки сами управляют своими ресурсами воспроизведения, включая текстуры, аудиоисточники
и буферы.

Все движки следуют одному жизненному циклу:

- `release()` идемпотентен, никогда не должен выполняться одновременно с плеером, который передаёт данные движку, и
  оставляет движок неактивным: `released()` равен true, а `texture()` возвращает 0.
- Плеер проверяет `supports(format, bits)` перед загрузкой и откатывается на 8-битный BGRA, если движок отказывается от
  раскладки.
- Загрузки никогда не бросают исключений: при сбое драйвера кадр отбрасывается с одной ошибкой в логе, а последний кадр
  остаётся на экране.
- Программные и headless-движки отдают ненулевое значение-заглушку (sentinel) вместо дескриптора GPU, поэтому
  сравнивайте дескриптор только с 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` и `frameBytes` вычисляют размер каждой плоскости по `format()`,
  `width()`, `height()` и `bits()` движка, например, чтобы рассчитать бюджет его памяти. Субдискретизированные плоскости
  округляются вверх, как в _FFmpeg_, поэтому нечётные размеры сохраняют последний столбец и строку цветности.

Работа с цветом:

- Движки OpenGL и Vulkan конвертируют YUV с той матрицей (BT.601, BT.709 или BT.2020), диапазоном и положением
  цветности, которые объявляет каждое видео. Если видео ничего не объявляет, они угадывают, как _mpv_: BT.601 для
  SD-кадров (уже 1280 пикселей и высотой до 576 строк), иначе BT.709.
- HDR в PQ и HLG отображается как SDR: цвета BT.2020 переводятся в BT.709, а светлые участки сжимаются так, чтобы пик в
  1000 нит достигал белого.
- Движки на одном контексте OpenGL или устройстве Vulkan собирают эту конвертацию один раз и делят её между собой. Она
  уходит вместе с работой по освобождению последнего движка (задачей, которую `release()` ставит в исполнитель
  рендеринга OpenGL, или колбэками `VKContext.retire`), поэтому освободите каждый движок и дайте этой работе
  выполниться, прежде чем уничтожать контекст или устройство.
- Программные движки получают BGRA, который _FFmpeg_ конвертирует с объявленными матрицей и диапазоном, без tone mapping
  для HDR.

OpenAL требует, чтобы его исходный контекст был текущим в каждом потоке, который управляет плеером, включая тикер
синхронизации. Движок Java Sound сам сериализует свои вызовы, поэтому ему не нужны дополнительные блокировки, а когда
аудиофрагмент превышает буфер линии, он заново открывает линию пошире, отбрасывая всё, что ещё оставалось в старой.

> [!IMPORTANT]
> **OpenAL:** 4-, 6-, 7- и 8-канальному звуку на обычном движке нужен `AL_EXT_MCFORMATS` (пространственные движки сводят
> всё в стерео), моно- и стереосэмплам float и double нужны `AL_EXT_FLOAT32` и `AL_EXT_DOUBLE` (surround во float идёт
> вместе с `AL_EXT_MCFORMATS`), а часам, которые учитывают задержку вывода устройства, нужен `AL_SOFT_source_latency`;
> без них звук конвертируется в то, что устройство умеет воспроизводить.
> [Обработчикам окружения](#обработчики-окружения), которые используют EFX, нужен `ALC_EXT_EFX`.

Автономное приложение (при открытии JAR WATERMeDIA) рендерит через Vulkan, если пользователь не выберет OpenGL; когда
Vulkan недоступен, этот запуск идёт на OpenGL, а сохранённый выбор остаётся прежним. `-Dwatermedia.engine=opengl` или
`-Dwatermedia.engine=vulkan` переопределяет движок на один запуск без сохранения. Приложение хранит свой движок, масштаб
интерфейса (`0` следует за монитором, иначе множитель от 1 до 3 с шагом 0.25, который в настройках отображается как
`Auto`, `x1.0`, `x1.25` и так далее), CRT-эффект и звук клика в `config/app.properties` в своей рабочей директории.

### Декодирование через Vulkan

По умолчанию `VKContext.deviceInfo()` возвращает null, и видео декодируется в другом месте, а затем загружается из RAM.
Переопределите его, описав, как было создано ваше устройство (цепочка возможностей, переданная в `vkCreateDevice`,
которая остаётся выделенной и неизменной, пока живёт устройство, плюс включённые расширения экземпляра и устройства и
очереди, созданные для каждого семейства), и _FFmpeg_ будет декодировать H.264, H.265 и AV1 через Vulkan Video, а движок
будет сэмплировать декодированные изображения без пересылки через RAM.

> [!IMPORTANT]
> Для декодирования через Vulkan нужны:
> - Экземпляр и устройство Vulkan 1.3 с включёнными `timelineSemaphore` и `synchronization2`.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` и расширение декодирования для каждого ускоряемого кодека:
>   `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` или `VK_KHR_video_decode_av1`.
> - Свободные очереди на вашем устройстве или расширения внешней памяти и семафоров для двойника; оба варианта описаны
>   ниже.
> - Нативные библиотеки с Vulkan Video (`CodecsAPI.vulkanDecode()` возвращает true) и включённый
>   `codecs.ffmpeg.hardwareAccel`.

Тогда _FFmpeg_ декодирует в одном из двух мест:

- **Ваше устройство**, если у него есть ещё и очереди, которыми может владеть _FFmpeg_: очередь с поддержкой compute
  (она же принимает transfer), отличная от `queue()`, плюс очередь декодирования видео, причём `queue()` создана
  последней в `queueFamily()`. Все остальные очереди всех семейств отходят _FFmpeg_, который отправляет в них работу из
  своих потоков, поэтому, пока существуют плееры, вы никогда не трогаете эти очереди и не вызываете `vkDeviceWaitIdle`;
  вместо этого ждите свою собственную очередь (`vkQueueWaitIdle` под `queueLock()`).
- **Двойник**, если у вашего устройства нет таких очередей, но включены `VK_KHR_external_memory_win32` и
  `VK_KHR_external_semaphore_win32` на Windows или `VK_KHR_external_memory_fd` и `VK_KHR_external_semaphore_fd` на
  других системах. Движок создаёт второе устройство на том же GPU с вашей цепочкой возможностей и расширениями, _FFmpeg_
  декодирует там, а движок импортирует каждое декодированное изображение в ваше устройство. Ваши очереди остаются только
  вашими.

В любом случае освобождайте каждый плеер до уничтожения устройства или его экземпляра: _FFmpeg_ использует их (включая
двойника), пока не исчезнет его последний декодер.

> [!IMPORTANT]
> Видео в 4:2:2, 4:4:4 и 12 бит декодируется на GPU только через _libplacebo_, которая превращает любую декодированную
> раскладку в SDR RGBA (HDR проходит tone mapping). Ей нужны `hostQueryReset`, `runtimeDescriptorArray`,
> `shaderStorageImageArrayNonUniformIndexing` и `maintenance4` на декодирующем устройстве, а на вашем собственном
> устройстве ещё и вторая очередь в `queueFamily()`; двойник включает эти возможности сам, если GPU их поддерживает. Без
> _libplacebo_ на GPU декодируются только потоки 4:2:0 (8 и 10 бит), и движок конвертирует их своими шейдерами.

## 3.4 ПРОСТРАНСТВЕННЫЙ ЗВУК

Создайте движок OpenAL через `PlayerAPI.alEngine(true)` до создания плеера. Пространственный режим зафиксирован на всё
время жизни движка: _FFmpeg_ сводит стерео- и surround-источники в стерео (центральный канал попадает в обе стороны,
моно-источники остаются моно), а движок воспроизводит их через синки (sinks), то есть позиционные моно-источники.
Обычная фабрика `alEngine()` воспроизводит все каналы на одном сухом источнике, привязанном к слушателю, хотя раскладки
каналов, которые устройство не умеет воспроизводить, всё равно могут быть сконвертированы в ближайшее количество
каналов. Java Sound возвращает `false` на пространственные обновления и не отдаёт нативный источник.

Движок стартует с одним синком, основным, который воспроизводит сухой звук `Mix.MONO`, привязанный к слушателю.
Передайте состояние `SpatialAudio`, чтобы разместить его в мире, или `null`, чтобы вернуться к сухому воспроизведению
относительно слушателя. Громкость, отключение звука, скорость, пауза и следование за часами (`sync`) не зависят от
пространственных настроек и доходят до каждого синка.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Создавайте, обновляйте и освобождайте движок в звуковом исполнителе хоста, когда исходный контекст OpenAL текущий. Хост
владеет устройством, контекстом и слушателем, и они должны пережить каждый плеер, который их использует.

- `FFMediaPlayer` использует собственные приватные потоки воспроизведения и, как и обычное воспроизведение через
  `ALEngine`, сейчас требует, чтобы контекст источника был текущим для всего процесса в этих потоках. Хосты, которые
  предоставляют свой аудиоконтекст только через привязку к потоку (thread-local), не поддерживаются: привязать его
  только в звуковом потоке вызывающего недостаточно.
- Нативные операции движка отклоняют чужой или отсутствующий контекст; они никогда не переключают и не пересоздают
  контекст хоста.
- Освобождайте плееры перед перезагрузкой устройства, а затем создавайте новые движки в новом контексте.
- `FFMediaPlayer.release()` прерывает свой пайплайн воспроизведения и дожидается его завершения перед удалением
  аудиоисточника; вызывайте его до уничтожения контекста и никогда как колбэк из этого пайплайна.

`SpatialAudio` проверяет, что позиции конечны и помещаются во float OpenAL, что `0 < referenceDistance < maxDistance` и
что rolloff конечен и неотрицателен; нулевой rolloff отключает затухание с расстоянием. То, как эти параметры ослабляют
звук, решает модель расстояния хоста, а API никогда не трогает глобальную модель расстояния, слушателя или скорость
источника, поэтому `maxDistance` не является универсальным радиусом тишины при любой модели OpenAL.

### Синки: стереопары и дополнительные динамики

Одно декодирование питает все синки пространственного движка, поэтому стереопанорама или динамик, размещённый в другом
месте, не стоят ни второго скачивания, ни второго декодирования. Каждый синк воспроизводит один `ALEngine.Mix`
декодированного звука: `LEFT`, `RIGHT` или `MONO` (среднее обоих каналов). Моно-источник воспроизводит одинаковые сэмплы
в любом миксе, поэтому стереопара никогда не замолкает на моно-медиа.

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

- Основной синк владеет `player.audioSource()`. Он ведёт часы медиа и живёт столько же, сколько движок; его `release()`
  возвращает `false`. `player.sinks()` перечисляет основной первым, а без пространственного движка OpenAL `sinks()` и
  `addSink(...)` дают пустой список или `null`.
- Каждый синк ставит в очередь одни и те же сэмплы, а воспроизведение, пауза, сброс, скорость и громкость выполняются
  одним пакетом на всех них, поэтому стереопара остаётся выровненной с точностью до сэмпла. Добавление синка во время
  воспроизведения или смена микса на стерео-медиа перестраивает каждую очередь по сэмплу основного синка, из-за чего
  синки замирают примерно на одно обновление микшера.
- У каждого синка свой `spatialAudio(...)`: адаптер окружения получает источник этого синка в `process` и `reset`, а
  `sink.release()` сбрасывает его перед удалением источника. Освобождение плеера освобождает все синки.
- Добавляйте, изменяйте и освобождайте синки в звуковом исполнителе хоста, когда контекст движка текущий, как и любое
  другое пространственное обновление. Их запросы (`source()`, `mix()`, `spatialAudio()`, `released()`) не требуют
  контекста.
- Хост может взять источник синка в свою звуковую систему и записывать его усиление (gain), высоту тона (pitch) и
  позицию, но никогда не должен запускать, ставить в очередь, снимать с очереди или удалять его: транспортом и буферами
  владеет движок. Новый синк стартует с текущими усилением и высотой тона движка.

### Обработчики окружения

Последний аргумент `SpatialAudio` представляет собой необязательный `SpatialAudio.Environment`, который применяет ваши
собственные эффекты, например окклюзию или реверберацию, к каждому источнику OpenAL. Это дверь для модов
пространственного звука: напишите в своём моде небольшой адаптер, который передаёт им каждый источник, и загружайте его,
только когда такой мод установлен.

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

- Держите один стабильный экземпляр обработчика между обновлениями и вызывайте `spatialAudio(...)` из звукового
  исполнителя хоста, когда контекст текущий.
- Каждое обновление восстанавливает исходную позицию в мире и очищает прежние фильтры и вспомогательные посылы
  (auxiliary sends) источника перед вызовом `process`, поэтому обработчик может сдвигать `AL_POSITION` и должен
  применять всё своё окружение при каждом вызове.
- Ограничивайте частоту обновлений на стороне хоста, а не выходите досрочно внутри обработчика, и распределяйте много
  плееров по разным тикам.
- Движок удаляет только свой источник и буферы, но никогда фильтры или слоты эффектов обработчика.
- Если `process` или `reset` бросает исключение, эффекты источника очищаются, а исключение пробрасывается дальше;
  падающий `reset` не может помешать удалению источника при освобождении.
- `auxOnly = true` просит обработчик выдавать только отражённый звук; сам по себе он не глушит прямой путь, поэтому
  отключайте звук плеера, когда нужна полная тишина.
- Обработчик выполняется только во время ваших явных обновлений и никогда из цикла декодирования _FFmpeg_ или цикла
  воспроизведения. Базовое позиционирование работает без EFX; обработчику, который использует EFX, нужно устройство,
  которое его поддерживает.

### Проверка

`SpatialAudioTest` покрывает отклонение неверных аргументов, реальные координаты и затухание источников OpenAL,
восстановление исходной позиции после колбэка, очистку эффектов, обработку исключений, несовпадающие контексты и поздние
вызовы после освобождения. Он также генерирует стерео-WAV и воспроизводит его через `FFMediaPlayer`, проверяя, что
стереодекодирование доходит до каждого синка как моно-PCM в реальных буферах OpenAL. `ALSinkTest` покрывает набор
синков, миксы во всех типах сэмплов, пакетное управление, обратное давление (backpressure), подключение синков по сэмплу
основного и восстановление после опустошения буфера (underrun). Тестам с устройством нужно устройство вывода OpenAL, а
случаям с декодированием ещё и нативные библиотеки _FFmpeg_.

## 3.5 СИНХРОННОЕ ВОСПРОИЗВЕДЕНИЕ

`PlayerAPI.serverPlayer()` создаёт `ServerMediaPlayer`: часы без медиа и движков, которые работают на любой стороне. Они
отвечают за расчёт времени: запуск, пауза, перемотка, скорость, повтор и переход через начало цикла или в `ENDED` идут
по системным часам, а каждое успешное изменение увеличивает `revision()`. Всё остальное на хосте: кто может управлять
часами, как их снимки доходят до клиентов и где сохраняется их позиция. У движков и плееров нет публичных конструкторов:
каждый экземпляр создаётся через `PlayerAPI`.

```java
ServerMediaPlayer clock = PlayerAPI.serverPlayer();
clock.syncDuration(durationMs);
clock.start();
// ON EVERY SERVER TICK: SEND clock.snapshot() WITH YOUR OWN PACKET WHEN clock.revision() MOVED
MediaPlayer player = PlayerAPI.player(mrl, gfxSupplier, sfxSupplier);
player.sync(snapshot); // ON THE CLIENT, FOR EVERY SNAPSHOT RECEIVED
```

Плеер, получивший снимок через `sync(PlayerState)` (или `sync(ByteBuffer)` для закодированной формы), с этого момента
следует за часами. Каждые 50 мс он:

- Повторяет статус снимка: запуск, паузу и остановку. Снимок с `BUFFERING`, который бывает только у собранного вручную
  снимка, удерживается как пауза.
- Перенимает его повтор и скорость.
- Возвращает воспроизведение на место через `seekQuick` с ограничением частоты, как только `drift()` превысит
  `tolerance(ms)` (по умолчанию одна секунда).

Последний полученный снимок всегда побеждает, поэтому отправляйте их в том порядке, в котором их выдали часы.
`authority()` возвращает этот снимок, `authorityTime()` экстраполирует, где часы находятся сейчас, а `following()`
сообщает, следует ли плеер за часами. Коррекция никогда не подстраивает скорость воспроизведения; она пропускается, пока
плеер загружается или буферизует, и на повторяющемся медиа идёт коротким путём через границу цикла.

Управление, вызванное у ведомого плеера, применяется сразу и отменяется следующим тиком, который с ним не согласен,
поэтому направляйте пользовательское управление к часам через собственные пакеты, а результат пусть доставит снимок.
Покадровый шаг во время следования отклоняется, а громкость, отключение звука, масштабирование и пространственный звук
всегда остаются локальными.

Часы держат свою позицию (ноль после `start()`), пока `syncDuration(ms)` или `live(true)` не скажет им, на какой
временной шкале они работают. Сообщите длительность один раз с клиента, который открыл источник (первое положительное
значение действует всё время жизни часов, а последующие отличающиеся значения игнорируются), и восстанавливайте
сохранённую позицию через `syncTime(ms)` после запуска часов, поскольку `start()` начинает с нуля. `canSeek()` равен
false, а `seek(...)` возвращает `false`, пока длительность неизвестна, и всегда в прямом эфире. `release()` замораживает
позицию и оставляет часы в `STOPPED` с новой ревизией, поэтому сохраните и отправьте этот последний снимок, прежде чем
избавляться от часов, иначе плееры продолжат экстраполировать предыдущий. Освобождайте каждый плеер, когда заканчивается
его сессия на хосте.

### Формат снимка

`MediaPlayer.PlayerState` представляет собой запись фиксированного размера в 27 байт в порядке big-endian (версия,
ревизия, статус, время, длительность, скорость, флаги). `PlayerState.read(ByteBuffer)` читает только эти байты и
оставляет последующие данные вашему транспорту; собственный порядок байтов буфера не важен, а отклонённые данные не
меняют позицию. Проверяйте, кто отправил снимок, в своём транспорте: библиотека никогда не определяет участников.
