# 0. ПОДКЛЮЧЕНИЕ
В Minecraft просто добавьте WATERMeDIA и _WATERMeDIA: Binaries_ как зависимости (см.
[Binaries и FFmpeg](#01-binaries-и-ffmpeg)) и объявите WATERMeDIA обязательной зависимостью в своём моде, в пределах
диапазонов из раздела [программные ограничения](RU-RU-1-Startup#11-программные-ограничения); загрузчик предоставит их во время
выполнения.

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    // HEY NEWBIE CODER: implementation IN MODDING ENVIRONMENTS DOESN'T SHIP DEPENDENCIES IN YOUR BUILT JAR
    // AND IS NEEDED SO THE NEOFORGE OR FABRIC RUNTIME CAN LOAD THEM
    implementation "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.1
    implementation "com.github.SrRapero720:watermedia-binaries:$binaries_version" // FFMPEG, YT-DLP AND BOTGUARD, OPTIONAL
}
```

В собственных Java-приложениях или Java-играх окружение должно предоставить:

```gradle
repositories {
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.1
    implementation "com.github.SrRapero720:watermedia-binaries:$binaries_version" // FFMPEG, YT-DLP AND BOTGUARD, OPTIONAL
    implementation "com.github.SrRapero720:waterconfig:1.0.0.1" // MIN WATERCONFIG VERSION
    implementation "com.google.code.gson:gson:2.10" // MIN GSON VERSION
    implementation "org.apache.logging.log4j:log4j-api:2.26.1" // MIN LOG4J VERSION, PLUS THE BACKEND YOUR APP LOGS WITH
    implementation "org.joml:joml:1.10.8" // MIN JOML VERSION
    // LWJGL 3.3.6 MODULES, ONLY FOR THE ENGINES YOU USE (SEE THE TABLE BELOW)
}
```

| Движок | Дополнительные библиотеки времени выполнения |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` и `lwjgl-opengl`, вместе с их нативными библиотеками |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` и `lwjgl-shaderc` (шейдеры компилируются во время выполнения), вместе с их нативными библиотеками (у `lwjgl-vulkan` нативные библиотеки есть только для macOS; Windows и Linux используют системный Vulkan) |
| `ALEngine` | _LWJGL_ `lwjgl` и `lwjgl-openal`, вместе с их нативными библиотеками |
| `JFXEngine` | Среда выполнения JavaFX 13+ |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Ничего дополнительного: их покрывает JDK |

- На Forge, NeoForge и Fabric WATERMeDIA включает _WATERCoNFIG_ как вложенный JAR, а остальные библиотеки уже
  поставляются с игрой.
- Автономный лаунчер скачивает недостающие библиотеки, когда они нужны, и использует только те, что совпадают с SHA-256,
  зафиксированным при сборке.
- Приложение, которое встраивает библиотеку, использует собственный classpath: то, что проект компилируется при
  разработке, ещё не значит, что установка Minecraft поставляет эти библиотеки.
- Binaries содержит _XZ_ внутри, а WATERMeDIA несёт биндинги _JavaCPP_ и _FFmpeg_.

Нативные библиотеки _FFmpeg_ покрывают эти платформы; изображения декодируются везде, где работает Java.

| Архитектура | Windows | Linux | macOS | Android |
| --- | --- | --- | --- | --- |
| x86_64 | ✅ | ✅ | ✅ | ⛔ |
| aarch64 | ⛔ | ✅ | ✅ | ⛔ |

> [!WARNING]
> Нативных библиотек _FFmpeg_ для Windows на ARM64 и для Android нет: изображения там по-прежнему декодируются, видео и
> аудио не воспроизводятся, а установленный Binaries проваливает запуск, если не включён `codecs.ffmpeg.disable`.

## 0.1 BINARIES И FFMPEG
> [!IMPORTANT]
> Аппаратному декодированию видео нужны GPU и драйвер, которые умеют декодировать этот кодек: NVIDIA (CUDA), Intel
> (QSV), AMD (AMF), Direct3D 11 или 12 на Windows, VideoToolbox на macOS, VAAPI, VDPAU или DRM на Linux, либо
> [Vulkan](RU-RU-3-Playing-media#декодирование-через-vulkan). Всё остальное, как и GPU, который не справляется, декодирует программно, а с
> `codecs.ffmpeg.hardwareAccel = false` декодирование всегда программное.

> [!NOTE]
> Настраивается: `codecs.ffmpeg.disable`, `customPath`, `hardwareAccel`, `analyzeDuration`, `probeSize`,
> `cache` и `cacheMaxResponse`. Смотрите их комментарии в `config/watermedia.toml`.

_WATERMeDIA: Binaries_ загружается вместе с WATERMeDIA и подготавливает нативные библиотеки до сети, кодеков и плеера.

- Клиентам Minecraft он обязателен; выделенные серверы могут обойтись без него, поскольку там он ничего не
  подготавливает.
- Приложения, встраивающие Java API, тоже могут обойтись без него и сохранить декодирование изображений и резолверы
  платформ без нативного кода; они теряют декодирование видео и платформы, работающие через _yt-dlp_.
- Отключение _FFmpeg_ (`codecs.ffmpeg.disable`) пропускает извлечение.
- У Binaries нет API для запуска или остановки: нативные файлы остаются на месте всё время работы процесса.
- _yt-dlp_ и _BotGuard_ скачиваются при первом использовании и проверяются перед запуском. Системные свойства
  `watermedia.ytdlp.binary` и `watermedia.botguard.binary` позволяют указать вместо них ваши собственные исполняемые
  файлы.

Для своей сборки _FFmpeg_ (например, _GPL_ с _x264_) укажите в `codecs.ffmpeg.customPath` папку с её разделяемыми
библиотеками. Нужны все библиотеки, которые загружает WATERMeDIA, из одной сборки _FFmpeg_ 9: `avutil-61`,
`swresample-7`, `avcodec-63`, `avformat-63`, `swscale-10` и `avfilter-12` (файлы `.dll` в Windows, `libavutil.so.61`
или `libavutil.61.dylib` и т. д. в остальных системах). Дальше папка загружается одним из двух способов:

- Только библиотеки: они работают с биндингами _WATERMeDIA: Binaries_, так что компилировать ничего не нужно. Это
  работает в Windows и Linux, а сборке для Windows нужен Vulkan и все остальные её DLL в `PATH`.
- Полный нативный набор: библиотеки и все файлы `jni*` их биндингов JavaCPP, собранные из тех же пресетов, что и
  WATERMeDIA. Он загружается сам на любой платформе, даже без Binaries.

Папка без какой-либо библиотеки или только с частью файлов `jni*` пропускается с предупреждением, и загружается
встроенная сборка. Сборки без сетевых патчей WATERMeDIA отказываются открывать ссылки, которым нужны cookie или вход
(см. [Доверие HTTPS и учётные данные](RU-RU-2-Managing-links#25-доверие-https-и-учётные-данные)). WATERMeDIA проверяет целостность только у
встроенных нативных библиотек.

## 0.2 КОНФИГУРАЦИЯ
> [!NOTE]
> Каждое поле объясняется в своём комментарии, а значения выбираете вы. Каждый раздел этого руководства перечисляет
> поля, которые на него влияют.

WATERMeDIA записывает свои настройки в `config/watermedia.toml` в рабочей директории, с комментарием над каждым полем.
Значения по умолчанию работают сразу, поля, читаемые при запуске, применяются при следующем запуске, а если какой-то
бэкенд кажется недоступным, первым делом проверьте этот файл.

- `codecs.*`: _FFmpeg_, аппаратное декодирование и декодеры изображений.
- `player.*`: качество по умолчанию, кэши и списки сайтов.
- `platforms.*`: контент для взрослых, поиск и аккаунты платформ.
- `network.*`: файловый сервер и веб-запросы.
