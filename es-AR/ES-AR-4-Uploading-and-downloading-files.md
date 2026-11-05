# 4. SUBIR Y DESCARGAR ARCHIVOS

> [!WARNING]
> El servidor habla HTTP plano: ponelo detrás de tu propio proxy HTTPS cuando quede expuesto a internet. Se niega a
> escuchar más allá de `127.0.0.1` con el token por defecto, y cambiar el token en cada actualización del servidor evita
> que cualquier desconocido suba archivos.

> [!NOTE]
> Configurable: `network.server`, `serverBindAddress`, `serverPort`, `remoteUrl`, `token`, `maxServerRequests`,
> `serverTimeout`, `maxUploadSize` y `maxStorageSize`. Mirá sus comentarios en `config/watermedia.toml`.

El servidor de archivos opcional guarda los archivos que suben tus jugadores y los comparte con todos a través de links
`water://remote/<id>`. Para usarlo:

1. Activalo con `network.server`: `DEDICATED` lo corre en servidores dedicados, `ALWAYS` también en clientes.
2. Abrí su puerto hacia afuera: el servidor no lo hace solo.
3. Apuntá `network.remoteUrl` a la dirección pública y al puerto del servidor, en el servidor y en cada cliente.
4. Dale al servidor y a cada cliente el mismo `network.token` personalizado.

Los archivos subidos quedan en `watermedia/files` dentro del directorio de trabajo del servidor; borralos de ahí para
liberar espacio.

## 4.1 SUBIDAS

```java
NetworkAPI.UploadStatus status = NetworkAPI.upload(new File("clip.mp4"));
// LATER, FROM A TICK OR A UI TIMER
if (status.completed()) {
    URI link = status.uri(); // water://remote/<id>, READY FOR PlayerAPI.mrl
} else if (status.failed()) {
    String reason = status.error();
}
```

`NetworkAPI.upload` sube en segundo plano y devuelve un `UploadStatus` por archivo: `percentage()` y `displaySpeed()`
siguen la transferencia, `cancel()` la frena y `error()` te dice por qué falló una.

## 4.2 DESCARGAS

> [!NOTE]
> Configurable: `network.timeout`, `maxRedirects` y `maxTextBytes`. Mirá sus comentarios en `config/watermedia.toml`.

Reproducí los archivos remotos como cualquier otro link: `PlayerAPI.mrl("water://remote/<id>")`. Para laburo HTTP común,
`NetRequest` (en `org.watermedia.api.util`) manda una solicitud con las mismas reglas de seguridad que la reproducción:

```java
try (NetRequest request = new NetRequest("https://example.com/pack.zip").httpsOnly().maxBytes(64L * 1024 * 1024)) {
    request.send();
    request.download(Path.of("pack.zip"), expectedSha256); // THE DIGEST IS MANDATORY
}
```

- `download(path, sha256)` escribe un archivo nuevo, lo verifica y lo borra cuando algo falla.
- Cada solicitud se manda una sola vez: configurala, hacé `send()` y leé su respuesta en un mismo hilo.
- `text()` e `inputStream()` devuelven el cuerpo de un estado de error en vez de lanzar una excepción, y `json(type)` lo
  mapea cuando es JSON (null para cualquier otro tipo); fijate `statusCode()`.
