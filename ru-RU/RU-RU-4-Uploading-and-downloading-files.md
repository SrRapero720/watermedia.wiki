# 4. ЗАГРУЗКА И СКАЧИВАНИЕ ФАЙЛОВ
> [!WARNING]
> Сервер работает по обычному HTTP: если он смотрит в интернет, поставьте его за HTTPS-прокси. С токеном по умолчанию он
> отказывается запускаться где-либо, кроме `127.0.0.1`: задайте свой токен и меняйте его при каждом обновлении сервера,
> чтобы посторонние не могли загружать файлы.

> [!NOTE]
> Настраивается: `network.server`, `serverBindAddress`, `serverPort`, `remoteUrl`, `token`, `maxServerRequests`,
> `serverTimeout`, `maxUploadSize` и `maxStorageSize`. Смотрите их комментарии в `config/watermedia.toml`.

Необязательный файловый сервер хранит файлы, которые загружают ваши игроки, и делится ими со всеми через ссылки
`water://remote/<id>`. Чтобы им пользоваться:

1. Включите его через `network.server`: `DEDICATED` запускает его на выделенных серверах, `ALWAYS` ещё и на клиентах.
2. Откройте его порт наружу: сам сервер этого не делает.
3. Укажите в `network.remoteUrl` публичный адрес и порт сервера, на сервере и на каждом клиенте.
4. Задайте серверу и каждому клиенту один и тот же собственный `network.token`.

При запуске сервер проверяет свой порт: он должен быть свободен на `serverBindAddress`, а `network.remoteUrl` должен
отвечать с этого же сервера. Если проверка не проходит (порт занят или закрыт, неверный `remoteUrl`, роутер без NAT
loopback), сервер остаётся выключенным, а в логе указана причина.

Загруженные файлы попадают в `watermedia/files` в рабочей директории сервера; удаляйте их оттуда, чтобы освободить
место.

## 4.1 ЗАГРУЗКА
```java
NetworkAPI.UploadStatus status = NetworkAPI.upload(new File("clip.mp4"));
// LATER, FROM A TICK OR A UI TIMER
if (status.completed()) {
    URI link = status.uri(); // water://remote/<id>, READY FOR PlayerAPI.mrl
} else if (status.failed()) {
    String reason = status.error();
}
```

`NetworkAPI.upload` загружает в фоне и возвращает по одному `UploadStatus` на файл: `percentage()` и `displaySpeed()`
отслеживают передачу, `cancel()` останавливает её, а `error()` сообщает, почему загрузка не удалась.

`NetworkAPI.serverEnabled()` сообщает, запущен ли файловый сервер. Хост, на котором он работает, сразу получает true;
остальные в фоне опрашивают `network.remoteUrl` и получают false, пока сервер не ответит. Получив true, метод так и
возвращает true, поэтому вызывайте его из тика или таймера интерфейса, прежде чем предлагать загрузку.

## 4.2 СКАЧИВАНИЕ
> [!NOTE]
> Настраивается: `network.timeout`, `maxRedirects` и `maxTextBytes`. Смотрите их комментарии в `config/watermedia.toml`.

Воспроизводите удалённые файлы как любую другую ссылку: `PlayerAPI.mrl("water://remote/<id>")`. Для обычной работы с
HTTP `NetRequest` (в `org.watermedia.api.util`) отправляет один запрос с теми же правилами безопасности, что и
воспроизведение:

```java
try (NetRequest request = new NetRequest("https://example.com/pack.zip").httpsOnly().maxBytes(64L * 1024 * 1024)) {
    request.send();
    request.download(Path.of("pack.zip"), expectedSha256); // THE DIGEST IS MANDATORY
}
```

- `download(path, sha256)` записывает новый файл, проверяет его и удаляет, если что-то пошло не так.
- Каждый запрос отправляется один раз: настройте его, выполните `send()` и прочитайте ответ в одном и том же потоке.
- `text()` и `inputStream()` возвращают тело ответа с ошибочным статусом, а не бросают исключение, а `json(type)`
  разбирает его, если это JSON (null для любого другого типа); проверяйте `statusCode()`.
