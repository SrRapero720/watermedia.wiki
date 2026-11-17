# 4. SUBIR Y DESCARGAR ARCHIVOS
> [!WARNING]
> El servidor es HTTP plano: cuando quede expuesto a internet, ponlo detrás de un proxy HTTPS. Con el token
> predeterminado se niega a arrancar fuera de `127.0.0.1`: pon uno propio y cámbialo en cada actualización del
> servidor para que ningún extraño pueda subir archivos.

> [!NOTE]
> Configurable: `network.server`, `serverBindAddress`, `serverPort`, `remoteUrl`, `token`, `maxServerRequests`,
> `serverTimeout`, `maxUploadSize` y `maxStorageSize`. Mira sus comentarios en `config/watermedia.toml`.

El servidor de archivos opcional guarda los archivos que suben tus jugadores y los comparte con todos mediante enlaces
`water://remote/<id>`. Para usarlo:

1. Actívalo con `network.server`: `DEDICATED` lo corre en servidores dedicados, `ALWAYS` también en los clientes.
2. Abre su puerto hacia el exterior: el servidor no lo hace por sí solo.
3. Apunta `network.remoteUrl` a la dirección pública y el puerto del servidor, en el servidor y en cada cliente.
4. Dale al servidor y a cada cliente el mismo `network.token` personalizado.

Al arrancar, el servidor revisa su puerto: debe estar libre en `serverBindAddress`, y `network.remoteUrl` debe
responder desde este mismo servidor. Si una revisión falla (puerto ocupado o cerrado, `remoteUrl` equivocado, un
router sin NAT loopback), el servidor se queda apagado y el log dice por qué.

Los archivos subidos quedan en `watermedia/files` dentro del directorio de trabajo del servidor; bórralos ahí para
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
siguen la transferencia, `cancel()` la detiene y `error()` dice por qué falló una.

`NetworkAPI.serverEnabled()` dice si el servidor de archivos está arriba. El equipo que lo aloja recibe true de
inmediato; los demás consultan `network.remoteUrl` en segundo plano y reciben false hasta que el servidor responde. Una
vez en true se queda así, así que consúltalo desde un tick o un temporizador de la interfaz antes de ofrecer subidas.

## 4.2 DESCARGAS
> [!NOTE]
> Configurable: `network.timeout`, `maxRedirects` y `maxTextBytes`. Mira sus comentarios en `config/watermedia.toml`.

Reproduce los archivos remotos como cualquier otro enlace: `PlayerAPI.mrl("water://remote/<id>")`. Para trabajo HTTP
simple, `NetRequest` (en `org.watermedia.api.util`) envía una solicitud con las mismas reglas de seguridad que la
reproducción:

```java
try (NetRequest request = new NetRequest("https://example.com/pack.zip").httpsOnly().maxBytes(64L * 1024 * 1024)) {
    request.send();
    request.download(Path.of("pack.zip"), expectedSha256); // THE DIGEST IS MANDATORY
}
```

- `download(path, sha256)` escribe un archivo nuevo, lo verifica y lo borra cuando algo falla.
- Cada solicitud se envía una sola vez: configúrala, haz `send()` y lee su respuesta en un mismo hilo.
- `text()` e `inputStream()` devuelven el cuerpo de un estado de error en lugar de lanzar una excepción, y `json(type)`
  lo convierte cuando es JSON (null para cualquier otro tipo); revisa `statusCode()`.
