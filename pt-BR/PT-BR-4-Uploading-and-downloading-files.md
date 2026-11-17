# 4. UPLOAD E DOWNLOAD DE ARQUIVOS
> [!WARNING]
> O servidor é HTTP puro: quando ele ficar exposto à internet, coloque-o atrás de um proxy HTTPS. Com o token padrão,
> ele se recusa a iniciar além de `127.0.0.1`: defina o seu próprio e troque-o a cada atualização do servidor para que
> nenhum estranho possa enviar arquivos.

> [!NOTE]
> Configurável: `network.server`, `serverBindAddress`, `serverPort`, `remoteUrl`, `token`, `maxServerRequests`,
> `serverTimeout`, `maxUploadSize` e `maxStorageSize`. Veja os comentários deles em `config/watermedia.toml`.

O servidor de arquivos opcional guarda os arquivos que os seus jogadores enviam e compartilha com todo mundo por links
`water://remote/<id>`. Para usá-lo:

1. Ative-o com `network.server`: `DEDICATED` o roda em servidores dedicados, `ALWAYS` também nos clientes.
2. Abra a porta dele para fora: o servidor não faz isso sozinho.
3. Aponte `network.remoteUrl` para o endereço público e a porta do servidor, no servidor e em todos os clientes.
4. Dê ao servidor e a todos os clientes o mesmo `network.token` personalizado.

Ao iniciar, o servidor verifica a sua porta: ela precisa estar livre em `serverBindAddress`, e `network.remoteUrl`
precisa responder a partir deste mesmo servidor. Se uma verificação falhar (porta ocupada ou fechada, `remoteUrl`
errado, um roteador sem NAT loopback), o servidor fica desligado e o log diz o motivo.

Os arquivos enviados vão parar em `watermedia/files` dentro do diretório de trabalho do servidor; apague-os lá para
liberar espaço.

## 4.1 UPLOADS
```java
NetworkAPI.UploadStatus status = NetworkAPI.upload(new File("clip.mp4"));
// LATER, FROM A TICK OR A UI TIMER
if (status.completed()) {
    URI link = status.uri(); // water://remote/<id>, READY FOR PlayerAPI.mrl
} else if (status.failed()) {
    String reason = status.error();
}
```

`NetworkAPI.upload` faz o upload em segundo plano e retorna um `UploadStatus` por arquivo: `percentage()` e
`displaySpeed()` acompanham a transferência, `cancel()` a interrompe e `error()` diz por que um deles falhou.

`NetworkAPI.serverEnabled()` diz se o servidor de arquivos está no ar. A máquina que o hospeda recebe true na hora; as
demais consultam `network.remoteUrl` em segundo plano e recebem false até o servidor responder. Depois de true, continua
true, então consulte-o a partir de um tick ou de um timer da interface antes de oferecer uploads.

## 4.2 DOWNLOADS
> [!NOTE]
> Configurável: `network.timeout`, `maxRedirects` e `maxTextBytes`. Veja os comentários deles em
> `config/watermedia.toml`.

Reproduza arquivos remotos como qualquer outro link: `PlayerAPI.mrl("water://remote/<id>")`. Para trabalho simples com
HTTP, o `NetRequest` (em `org.watermedia.api.util`) envia uma requisição com as mesmas regras de segurança da
reprodução:

```java
try (NetRequest request = new NetRequest("https://example.com/pack.zip").httpsOnly().maxBytes(64L * 1024 * 1024)) {
    request.send();
    request.download(Path.of("pack.zip"), expectedSha256); // THE DIGEST IS MANDATORY
}
```

- `download(path, sha256)` grava um arquivo novo, verifica e o apaga quando algo falha.
- Cada requisição é enviada uma vez só: configure, chame `send()` e leia a resposta numa única thread.
- `text()` e `inputStream()` retornam o corpo de um status de erro em vez de lançar exceção, e `json(type)` faz o bind
  dele quando é JSON (null para qualquer outro tipo); confira `statusCode()`.
