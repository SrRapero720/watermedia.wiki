# 0. ПОДКЛЮЧЕНИЕ

В среде Minecraft отсюда ничего не требуется, кроме соблюдения диапазона версий jar: добавьте WATERMeDIA как зависимость
времени компиляции, объявите её обязательной зависимостью вашего мода в пределах диапазонов из раздела
[программные ограничения](RU-RU-1-Startup#11-программные-ограничения), и загрузчик предоставит её во время выполнения. Клиентам также
нужен установленный _WATERMeDIA: Binaries_ (см. [Binaries и FFmpeg](#01-binaries-и-ffmpeg)).

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compileOnly "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.0
}
```

В собственных Java-приложениях или Java-играх окружение должно предоставить:

```gradle
repositories {
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.SrRapero720:watermedia:$watermedia_version"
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
- Автономный лаунчер извлекает этот JAR во временный файл, добавляет его в classpath перезапущенной JVM и по мере
  необходимости скачивает остальные библиотеки времени выполнения из своего списка; кэшированная или скачанная
  библиотека попадает в classpath, только если совпадает с SHA-256, зафиксированным при сборке.
- Приложение, которое встраивает библиотеку, использует собственный classpath. Зависимости Gradle для разработки не
  доказывают, что установка Minecraft поставляет остальные библиотеки.
- JAR Binaries встраивает и перемещает (relocate) свою зависимость _XZ_, а JAR WATERMeDIA содержит свои биндинги
  _JavaCPP_ и _FFmpeg_.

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
> `trackPacketReads`, `cache` и `cacheMaxResponse`. Смотрите их комментарии в `config/watermedia.toml`.

_WATERMeDIA: Binaries_ требует WATERMeDIA и загружается вместе с ней, подготавливая нативные библиотеки сразу после
конфигурации и до модулей сети, кодеков и плеера.

- Клиентам Minecraft он обязателен; выделенные серверы могут обойтись без него, поскольку там он ничего не
  подготавливает.
- Приложения, встраивающие Java API, тоже могут обойтись без него и сохранить декодирование изображений и резолверы
  платформ без нативного кода; они теряют декодирование видео и платформы, работающие через _yt-dlp_.
- Отключение _FFmpeg_ (`codecs.ffmpeg.disable`) пропускает извлечение.
- Пути к нативным библиотекам остаются опубликованными всё время жизни процесса, а отдельного API для инициализации или
  завершения Binaries нет.
- _yt-dlp_ и _BotGuard_ скачиваются при первом использовании и проверяются перед запуском. Системные свойства
  `watermedia.ytdlp.binary` и `watermedia.botguard.binary` позволяют указать вместо них ваши собственные исполняемые
  файлы.

Собственные сборки _FFmpeg_ указываются в `codecs.ffmpeg.customPath`: это папка с нативными библиотеками, а не программа
`ffmpeg.exe`. Они могут использовать GPL, LGPL или любую другую заявленную лицензию и версию: загрузчик проверяет
необходимые нативные возможности, а не белый список версий или лицензий, и проверяет целостность только у встроенных
нативных библиотек. При этом им всё равно нужны JNI-биндинги, совместимые с Java API, который использует WATERMeDIA, а
также поддержка TLS, как у встроенной сборки (см. [Доверие HTTPS и учётные данные](RU-RU-2-Managing-links#25-доверие-https-и-учётные-данные)).

## 0.2 КОНФИГУРАЦИЯ

> [!NOTE]
> Каждое поле настраивается и описывает себя само: его комментарий в `config/watermedia.toml` и есть документация о том,
> как оно работает, а значения выбираете вы. Каждый раздел этого руководства перечисляет поля, которые на него влияют.

WATERMeDIA записывает свои настройки в `config/watermedia.toml` в рабочей директории, с комментарием над каждым полем.
Значения по умолчанию работают сразу, поля, читаемые при запуске, применяются при следующем запуске, а если какой-то
бэкенд кажется недоступным, первым делом проверьте этот файл.

- `codecs.*`: _FFmpeg_, аппаратное декодирование и декодеры изображений.
- `player.*`: качество по умолчанию и кэши.
- `platforms.*`: контент для взрослых, поиск и аккаунты платформ.
- `network.*`: файловый сервер и веб-запросы.
