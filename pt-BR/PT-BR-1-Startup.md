# 1. INICIALIZAÇÃO

Nos modloaders populares e suportados nativamente, como Forge, NeoForge e Fabric, o loader inicia o WATERMeDIA para
você: não precisa seguir esta seção.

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

Então `steps()` é 5 com o Binaries e 4 sem ele, e `loading()`, `step()` e `steps()` podem ser consultados com segurança
de qualquer thread para uma tela de carregamento.

- `start` carrega cada módulo uma vez durante toda a vida do processo. Nada é descarregado nunca: não existe stop, um
  segundo `start` lança exceção, e uma inicialização que falhou não pode ser repetida no mesmo processo.
- Um diretório temporário null vira `<java.io.tmpdir>/watermedia` e um diretório de trabalho null vira o diretório
  atual. O último argumento escolhe o ambiente de cliente; os módulos exclusivos do cliente (Binaries, codecs, player)
  pulam a inicialização num servidor dedicado.
- As partes opcionais (o servidor de arquivos, o _FFmpeg_) registram a falha no log e ficam desligadas enquanto o
  carregamento termina, então confira a capacidade de que você precisa, como `CodecsAPI.ffmpegLoaded()`.
- Qualquer outra falha (a configuração, um módulo Binaries instalado) faz `start` lançar `IllegalStateException` com
  essa falha como causa, e `loaded()` continua false.
- `start` se recusa a rodar a partir de uma thread de trabalho do WATERMeDIA, então nunca o chame de um dos callbacks
  dele.

Cada API sabe sozinha se o seu módulo carregou:

- `PlayerAPI.mrl` e os players de `PlayerAPI.player` lançam `IllegalStateException` até o módulo do player iniciar, e
  sempre lançam em servidores dedicados.
- `NetworkAPI.upload` lança exceção até o módulo de rede iniciar. Ele também rejeita na hora qualquer coisa que não seja
  um arquivo existente; já um servidor remoto inacessível ou mal configurado faz falhar o status retornado.
- A `PlatformAPI` não precisa de inicialização: o registro dela é estático e `register`, `fetch` e `search` funcionam a
  qualquer momento. Os handlers que precisam do Binaries (YouTube, _yt-dlp_) falham com a sua própria
  `PlatformException` até ele carregar, e sempre em servidores dedicados; sem o JAR do Binaries eles não existem, então
  `fetch` retorna null para os links deles.
- A decodificação de imagens em Java puro pela `CodecsAPI`, o `ServerMediaPlayer`, o `MathUtil` e o `MathEases` não
  precisam de inicialização nenhuma.

Um player é dono das engines criadas pelos suppliers que você passa para `PlayerAPI.player`. Crie as engines sob demanda
pelos suppliers, para que uma fonte indisponível não vaze recursos nativos pré-alocados. O seu app é dono dos seus
contextos OpenGL, Vulkan e OpenAL: libere cada player no contexto certo do host antes de destruir esses contextos, e
crie engines novas depois de recarregar um dispositivo ou contexto. As bibliotecas nativas nunca são descarregadas e não
podem trocar de versão dentro de uma JVM em execução.

## 1.1 RESTRIÇÕES DE SOFTWARE

### Launchers bloqueados

Os bootstraps do Minecraft se recusam a iniciar quando o _TLauncher_ abriu o jogo. Eles o detectam pelo mod de skins que
ele injeta, pelas classes, pelos arquivos no class path, pelas opções da JVM, pelas threads e pelos processos pai, e
falham dizendo qual foi a evidência; restos de uma instalação antiga na pasta do jogo ou no perfil do usuário só geram
um aviso no log. Apps que incorporam a biblioteca pulam essa verificação.

### Versões compatíveis

Forge, NeoForge e Fabric carregam o WATERMeDIA em clientes e servidores dedicados, e rejeitam versões do Minecraft fora
desta lista:

| Minecraft | Forge | NeoForge | Fabric Loader |
| --- | --- | --- | --- |
| 1.18.2 | 40.3.10 ou 40.x mais recente | ⛔ | 0.14 ou 0.x mais recente |
| 1.19.2 | 43.5.0 ou 43.x mais recente | ⛔ | 0.14 ou 0.x mais recente |
| 1.20.1 | 47.4.2 ou 47.x mais recente | ⛔ | 0.14 ou 0.x mais recente |
| 1.21.1 | 52.1.1 ou 52.x mais recente | 21.1.0 ou 21.1.x mais recente | 0.14 ou 0.x mais recente |
| 1.21.11 | 61.0.5 ou 61.x mais recente | 21.11.0 ou 21.11.x mais recente | 0.14 ou 0.x mais recente |
| 26.1.2 | 64.x | 26.1.2.x | 0.14 ou 0.x mais recente |
| 26.2 | 65.x | 26.2.0.x | 0.14 ou 0.x mais recente |

- No Minecraft, é aceito do Java 17 até o 25.
- O WATERMeDIA e o Binaries se aceitam entre si da 3.0.0 até a 3.1.0 (sem incluí-la); as builds BETA antigas da 3.0.0
  são rejeitadas.
- O Fabric não consegue limitar uma dependência aos clientes, então o bootstrap dele exige o Binaries nos clientes e o
  manifesto dele rejeita versões incompatíveis do Binaries.

## 1.2 PACOTES PÚBLICOS E INTERNOS

A API pública são os pacotes `org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player` e `api.util`,
sem os seus subpacotes. Todo o resto é interno: os readers, encoders e estruturas de chunk dos codecs, as filas e caches
do player, as plataformas embutidas, o bootstrap, `org.watermedia.tools` e os bindings do _FFmpeg_ incluídos. O Binaries
também usa `org.watermedia.tools` para os seus utilitários de digest, arquivos e JSON.

O JAR não declara nenhum módulo Java, então nenhum loader bloqueia os pacotes internos; mesmo assim, trate essa
fronteira como o contrato e use os pontos de entrada públicos, como `PlayerAPI.player` e `PlatformAPI.fetch`, em vez das
classes internas por trás deles. Quem contribui pode rodar `gradle javadocInventory` na raiz do projeto para listar a
documentação que falta nos métodos públicos, com nomes de arquivo e números de linha; ele só gera o relatório e só
verifica os pacotes públicos listados em `public_packages` do `gradle.properties`.

> [!WARNING]
> A `CodecsAPI` é experimental: `decode`, `reader`, `sniff` e `encoder`, além do `ImageReader`, do `Encoder` e dos
> filtros que eles entregam, podem mudar ou quebrar em qualquer atualização sem seguir o esquema de versões, então não
> use ainda nos seus mods. Os players de mídia já usam os codecs para você, e as verificações de status
> (`ffmpegLoaded()`, `ffmpegError()`, `vulkanDecode()`) são seguras de chamar.

## 1.3 DIAGNÓSTICO E EXEMPLOS

Os loggers do projeto são `watermedia` e `watermedia_binaries`; coloque esses nomes em DEBUG para diagnóstico.

- As mensagens de log do projeto mostram os links de mídia por completo, para que caminhos e IDs continuem úteis na
  depuração. Elas mascaram senhas em links (`user:password@`), tokens JWT soltos, valores de `Authorization` e `Cookie`,
  argumentos de sessão do Minecraft e pares `key=value` com cara de segredo (os uploads de log do app passam pelo mesmo
  filtro). Stack traces de exceções que carregam um segredo mantêm o tipo, a pilha, as causas e as falhas suprimidas
  como texto sanitizado.
- Nada é agregado por janela de tempo: uma anomalia que pode se repetir (um buffer de frames curto, um layout recusado,
  um callback que falha, um upload rejeitado) é registrada na primeira ocorrência em cada engine, player, servidor ou
  cache e depois fica em silêncio, e as iterações lentas de reprodução são contadas e relatadas uma vez quando a
  execução termina.
- O _FFmpeg_ ainda escreve as suas próprias linhas de log nativas na saída de erro do processo, fora dos loggers do
  projeto e do mascaramento deles; o roteamento delas pelo logger do projeto está pronto, mas desativado até macOS e
  Linux serem validados.
- `-Dwatermedia.glchecks=true` ativa as verificações de erro do OpenGL no caminho de upload da engine.

`src/test/java/org/watermedia/ApiGuideExample.java` compila o uso das factories de todas as engines gráficas e de áudio
e dos dois lados da reprodução sincronizada, o relógio e um seguidor. O exemplo de decodificação de imagem dele, que
filtra cada frame por um `DownscaleFilter`, roda em `ApiGuideExampleTest`; o comportamento de GUI, de dispositivo de
áudio e do Minecraft precisa da integração de host correspondente. As suítes de teste normais de reprodução e de áudio
espacial cobrem separadamente o comportamento real do _FFmpeg_ e do OpenAL. As execuções de teste iniciadas com
`-Prequire_natives=true` (os jobs nativos da CI) falham em vez de pular quando os nativos do _FFmpeg_ estão faltando.
