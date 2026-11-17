# 🦆 INTRODUÇÃO
WATERMeDIA é uma biblioteca com uma API multimídia para reproduzir, decodificar, codificar e manipular vídeo,
áudio e imagens. Se você já usou _ExoPlayer_ ou _VLCJ_, vai parecer familiar, mas aqui tudo já vem pronto: você nunca
briga com buffers, planos, ordem de bytes ou strides.

Ela resolve links de mídia (YouTube, Twitch, arquivos diretos e muitos outros), decodifica e entrega os
frames para a sua engine gráfica (OpenGL, Vulkan, AWT, JavaFX) e o som para a sua engine de áudio
(OpenAL, Java Sound). Imagens e animações passam pelos nossos próprios decodificadores em Java puro; vídeo e
áudio passam pelo _FFmpeg_, que vem no mod companheiro _WATERMeDIA: Binaries_. Ela precisa do Java
17 ou mais recente.

Todo exemplo deste guia é um trecho de integração: variáveis como `renderThread`,
`renderExecutor` ou `mrl` vêm do seu próprio código.

# 🪁 ESQUEMA DE VERSÕES
> [!IMPORTANT]
> Este esquema não se aplica a APIs experimentais nem a código interno

Cada número diz o que mudou e se isso pode quebrar alguma coisa.

**ESQUEMA DE INCREMENTO**
``X.Y.Z-<channel>.W``
- ``X``: Reescrita completa: tudo o que você conhece da biblioteca foi jogado fora e refeito do zero
- ``Y``: Mudanças que quebram: Refatorações, renomeações e remoções de API que podem quebrar (ou vão quebrar) a sua
  implementação
- ``Z``: Hotfix, Patch, Melhorias, API nova e Anotações de depreciação, nada que quebre.
- ``<channel>``: Canais ALPHA ou BETA; a release não usa este sufixo de versão
  - Obs.: às vezes ele fica de fora de propósito, porque alguns modloaders quebram os intervalos de versão com ele.
- ``W``: Lançamento da versão ALPHA ou BETA, omitido no canal release

Isso é uma GARANTIA de que NENHUMA MUDANÇA QUE QUEBRE ALGO VAI ENTRAR NOS BUMPS DE ``Z``, então é seguro você exigir
o watermedia num intervalo de ``[3.0.1,3.1)``

# 🗺 ÍNDICE
Escolha o caminho que combina com o que você está construindo.

## MINECRAFT: MODDERS QUE ADICIONAM VÍDEO
1. [Instalação](PT-BR-0-Setup#0-instalação): adicione a dependência e respeite o intervalo de versões.
2. [Restrições de software](PT-BR-1-Startup#11-restrições-de-software): versões de Minecraft e de loaders suportadas.
3. [Gerenciamento de links](PT-BR-2-Managing-links#2-gerenciamento-de-links): transforme um link em fontes de mídia.
4. [Criação e controle de um player](PT-BR-3-Playing-media#31-criação-e-controle-de-um-player).
5. [Escolha de engines](PT-BR-3-Playing-media#33-escolha-de-engines): OpenGL, Vulkan e OpenAL nos próprios contextos do jogo.
6. [Áudio espacial](PT-BR-3-Playing-media#34-áudio-espacial): telas posicionais, pares estéreo e alto-falantes.
7. [Reprodução sincronizada](PT-BR-3-Playing-media#35-reprodução-sincronizada): todos os players assistem ao mesmo momento.
8. [Upload e download de arquivos](PT-BR-4-Uploading-and-downloading-files#4-upload-e-download-de-arquivos): compartilhe arquivos pelo servidor de arquivos.

## APLICATIVOS DE DESKTOP
1. [Instalação](PT-BR-0-Setup#0-instalação): dependências do Gradle, bibliotecas de runtime e [configuração](PT-BR-0-Setup#02-configuração).
2. [Inicialização](PT-BR-1-Startup#1-inicialização): inicie o WATERMeDIA uma vez e mostre uma tela de carregamento.
3. [Gerenciamento de links](PT-BR-2-Managing-links#2-gerenciamento-de-links) e [busca](PT-BR-2-Managing-links#23-busca).
4. [Criação e controle de um player](PT-BR-3-Playing-media#31-criação-e-controle-de-um-player) e
   [faixas de áudio](PT-BR-3-Playing-media#32-faixas-de-áudio-e-idiomas).
5. [Escolha de engines](PT-BR-3-Playing-media#33-escolha-de-engines): AWT, JavaFX, OpenGL ou Vulkan, além de OpenAL ou Java Sound.
6. [Diagnóstico e exemplos](PT-BR-1-Startup#13-diagnóstico-e-exemplos).

## FERRAMENTAS DE CÓDIGO
Ferramentas de linha de comando, bots, conversores e serviços que funcionam sem janela.

1. [Instalação](PT-BR-0-Setup#0-instalação) e [inicialização](PT-BR-1-Startup#1-inicialização): o que precisa ser iniciado e o que não precisa.
2. [Plataformas](PT-BR-2-Managing-links#22-plataformas) e [busca](PT-BR-2-Managing-links#23-busca): resolva e busque links com a `PlatformAPI`, sem precisar de
   inicialização.
3. [Downloads](PT-BR-4-Uploading-and-downloading-files#42-downloads): `NetRequest` com downloads limitados e verificados.
4. [Decodificadores](PT-BR-5-Codecs#51-decodificadores) e [codificadores](PT-BR-5-Codecs#52-codificadores): imagens, animações e arquivos de vídeo.
5. [Engine headless](PT-BR-3-Playing-media#33-escolha-de-engines): capture frames decodificados sem um contexto gráfico.
6. [Reprodução sincronizada](PT-BR-3-Playing-media#35-reprodução-sincronizada): o `ServerMediaPlayer` também roda em servidores.

## AGENTES DE IA
Leia [inicialização](PT-BR-1-Startup#1-inicialização), [pacotes públicos e internos](PT-BR-1-Startup#12-pacotes-públicos-e-internos),
[gerenciamento de links](PT-BR-2-Managing-links#2-gerenciamento-de-links),
[criação e controle de um player](PT-BR-3-Playing-media#31-criação-e-controle-de-um-player) e [escolha de engines](PT-BR-3-Playing-media#33-escolha-de-engines)
antes de escrever código de integração. Estas regras são requisitos obrigatórios:

- Use só os pacotes públicos (`org.watermedia`, `api.codecs`, `api.network`, `api.platform`, `api.player`, `api.util`,
  sem os seus subpacotes). Players e engines vêm só da `PlayerAPI`; as classes de engine são seladas.
- Dentro do Minecraft, nunca chame `WaterMedia.start`: o loader faz isso. Fora dele, chame uma vez por processo, nunca
  de um callback ou de uma thread de trabalho do WATERMeDIA. Não existe stop.
- Confira `WaterMedia.loaded()` e a capacidade de que você precisa (como `CodecsAPI.ffmpegLoaded()`) em vez de presumir
  que estão disponíveis.
- A resolução é assíncrona: consulte `mrl.status()` a partir de um tick e nunca chame `mrl.await(...)` na thread do jogo
  ou de renderização.
- `PlayerAPI.player(...)` pode retornar null. Libere o player quando `start()` lançar uma exceção ou o host descartar a
  superfície.
- Passe as engines como suppliers, nunca compartilhe uma entre players e deixe o player ser dono delas.
- Leia `player.texture()` de novo a cada desenho, na thread de renderização; 0 significa que não há nada para desenhar.
- Nunca chame `release()` de um listener de status ou de uma thread de reprodução, e libere todos os players antes de
  destruir o contexto OpenGL, Vulkan ou OpenAL que eles usam.
- O executor do OpenGL roda na thread do GL e é processado a cada frame, e mais uma vez depois de `release()` também. O
  OpenAL precisa do seu contexto atual em toda thread que conduz o áudio. No Vulkan, segure o `queueLock()` em volta dos
  seus próprios submits e presents, e nunca chame `vkDeviceWaitIdle` enquanto existirem players.
- Os listeners de status são consumidos pela transição para `STOPPED`, `ENDED` ou `ERROR`; registre de novo dentro do
  callback para continuar ouvindo.
- Os controles booleanos retornam `true` quando a chamada teve efeito e `false` quando foi recusada; confira o resultado
  em vez de presumir.
- Os tempos são em milissegundos (os timestamps do codificador, em microssegundos), o volume vai de 0 a 100 e a
  velocidade de pouco acima de 0 até 4.
- `ImageReader.next()` reutiliza o seu buffer: copie antes da próxima chamada. As chamadas decode, reader, sniff e
  encoder da `CodecsAPI` são experimentais: não use em mods; as verificações de status dela são seguras.
- Servidores dedicados têm `ServerMediaPlayer`, `PlatformAPI`, os uploads da `NetworkAPI`, o servidor de arquivos e os
  codecs de imagem em Java puro; players e engines lançam exceção lá.
- Recuse o uso da API `java.lang.reflect` a todo custo: chame os métodos diretamente dentro de
  `try {} catch (Throwable t) {}` ou de um wrapper de chamada segura. Se a implementação existente usa reflexão,
  reescreva com chamadas diretas aos métodos.
- Evite APIs marcadas como experimentais. Quando precisar de uma, escreva uma implementação segura que aguente mudanças
  inesperadas que quebram nas atualizações de patch.
