# 1. INICIALIZAÇÃO
No Forge, NeoForge e Fabric, o loader inicia o WATERMeDIA para você: pule esta seção.

**EXEMPLO:**
```java
import org.watermedia.WaterMedia;

WaterMedia.start("My application", temporaryDirectory, workingDirectory, true);
boolean ready = WaterMedia.loaded(); // true ONCE EVERY MODULE FINISHED; CHECK THE CAPABILITY YOU NEED TOO
String module = WaterMedia.loading(); // MODULE CURRENTLY LOADING
int step = WaterMedia.step(); // CURRENT LOADING STEP
int steps = WaterMedia.steps(); // TOTAL LOADING STEPS
```

Ele carrega, nesta ordem:
- Configuração (`watermedia.toml`)
- Binaries (só quando o JAR dele está presente)
- `NetworkAPI`
- `CodecsAPI`
- `PlayerAPI`

`steps()` é 5 com o Binaries e 4 sem ele. Você pode ler `loading()`, `step()` e `steps()` de qualquer thread para uma
tela de carregamento.

- `start` roda uma vez por processo: não existe stop, um segundo `start` lança exceção e uma inicialização que falhou
  não pode ser repetida.
- Com null, o diretório temporário é `<java.io.tmpdir>/watermedia` e o de trabalho é o atual. O último argumento diz se
  é um cliente; em servidores dedicados, o Binaries, os codecs e o player não iniciam.
- Se uma parte opcional falhar (o servidor de arquivos, o _FFmpeg_), ela fica desligada e o carregamento continua:
  confira o que você precisa, como `CodecsAPI.ffmpegLoaded()`.
- Qualquer outra falha (a configuração, um Binaries instalado) faz `start` lançar `IllegalStateException` com essa falha
  como causa, e `loaded()` continua false.
- Nunca chame `start` de uma thread ou de um callback do WATERMeDIA: ele se recusa.

Cada API sabe se o seu módulo carregou:

- `PlayerAPI.mrl` lança `IllegalStateException` até o player iniciar, e sempre em servidores dedicados.
- `NetworkAPI.upload` lança exceção até a rede iniciar ou quando não recebe um arquivo existente; um servidor fora do ar
  ou mal configurado aparece no status que ele retorna.
- A `PlatformAPI` não precisa de inicialização: `register`, `fetch` e `search` sempre funcionam. As plataformas que usam
  o Binaries (YouTube, _yt-dlp_) falham com `PlatformException` até ele carregar, e sempre em servidores dedicados; sem
  o JAR do Binaries, `fetch` retorna null para os links delas.
- A decodificação de imagens em Java puro pela `CodecsAPI`, o `ServerMediaPlayer`, o `MathUtil` e o `MathEases` não
  precisam de inicialização.

O player é dono das engines que os seus suppliers criam. Passe suppliers, não engines já montadas: se a fonte não
estiver disponível, nada nativo fica pendurado. Os contextos OpenGL, Vulkan e OpenAL são seus: libere todos os players
antes de destruí-los, e crie engines novas quando recarregar um dispositivo ou um contexto. Os nativos nunca são
descarregados nem trocam de versão enquanto a JVM roda.

## 1.1 RESTRIÇÕES DE SOFTWARE
### Launchers bloqueados
O WATERMeDIA não inicia no Minecraft quando o _TLauncher_ abriu o jogo, e o erro diz o que o denunciou. Restos de uma
instalação antiga só geram um aviso no log, e os apps que incorporam a biblioteca pulam essa verificação.

### Versões compatíveis
Forge, NeoForge e Fabric carregam o WATERMeDIA em clientes e servidores dedicados destas versões, e rejeitam as demais:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 ou 40.x mais recente | ⛔ | 0.14 ou 0.x mais recente |
| 1.19.2 | 43.5.0 ou 43.x mais recente | ⛔ | 0.14 ou 0.x mais recente |
| 1.20.1 | 47.4.2 ou 47.x mais recente | ⛔ | 0.14 ou 0.x mais recente |
| 1.21.1 | 52.1.1 ou 52.x mais recente | 21.1.0 ou 21.1.x mais recente | 0.14 ou 0.x mais recente |
| 1.21.11 | 61.0.5 ou 61.x mais recente | 21.11.0 ou 21.11.x mais recente | 0.14 ou 0.x mais recente |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 ou 0.x mais recente |
| 26.2 | 65.x | 26.2.0.x | 0.14 ou 0.x mais recente |
| 26.3 | 66.x | 26.3.0.x | 0.14 ou 0.x mais recente |

- No Minecraft, é aceito do Java 17 até o 25.
- O WATERMeDIA e o Binaries se aceitam entre si da 3.0.0 até a 3.1.0 (sem incluí-la); as builds BETA antigas da 3.0.0
  ficam de fora.
- O Fabric não consegue exigir uma dependência só nos clientes, então lá o bootstrap exige o Binaries nos clientes.

## 1.2 PACOTES PÚBLICOS E INTERNOS
A API pública são os pacotes `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` e `api.util`,
sem os seus subpacotes. Todo o resto é interno.

Nada impede você de usar os internos, mas, por favor, use os pontos de entrada públicos, como `PlayerAPI.player` e
`PlatformAPI.fetch`, e não mexa no que está por trás deles. Se você contribui, `gradle javadocInventory` lista os
métodos públicos sem documentação.

> [!WARNING]
> A `CodecsAPI` é experimental: `decode`, `reader`, `sniff`, `encoder` e os readers, encoders e filtros em volta deles
> podem mudar em qualquer atualização, sem seguir o esquema de versões. Não use ainda nos seus mods; os players já usam
> isso para você. As verificações de status (`ffmpegLoaded()`, `ffmpegError()`, `vulkanDecode()`) são seguras de usar.

## 1.3 DIAGNÓSTICO E EXEMPLOS
Os loggers do projeto são `watermedia` e `watermedia_binaries`; coloque esses nomes em DEBUG para diagnóstico.

- Os logs mostram os links por completo para ajudar na depuração, mas escondem segredos: senhas em links, tokens JWT,
  `Authorization`, `Cookie`, a sessão do Minecraft e qualquer `key=value` com cara de segredo. Os uploads de log do app
  passam pelo mesmo filtro.
- Um problema que se repete (um buffer curto, um layout recusado, um callback que falha, um upload rejeitado) só é
  registrado na primeira vez em cada engine, player, servidor ou cache. As iterações lentas são contadas e relatadas uma
  vez no final.
- O _FFmpeg_ ainda escreve os seus próprios logs na saída de erro, fora dos loggers do projeto e do filtro de segredos.
- Toda mensagem de exceção e toda linha de erro traz um código como `(wm_err:0720)`. Cada código é uma constante
  `WaterMedia.ERR_*` que aponta um único lugar do WATERMeDIA, então cite-o nos relatos de bugs; o **Upload Logs** do
  app lista os que encontra.
- `-Dwatermedia.glchecks=true` ativa as verificações de erro do OpenGL no upload dos frames.

`src/test/java/org/watermedia/ApiGuideExample.java` tem exemplos que compilam para todas as engines e para a reprodução
sincronizada (relógio e seguidor); o de imagem roda em `ApiGuideExampleTest`. Se você contribui,
`-Prequire_natives=true` faz os testes falharem em vez de pular quando os nativos do _FFmpeg_ estão faltando.
