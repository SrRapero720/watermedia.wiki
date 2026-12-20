# 0. INSTALAÇÃO
No Minecraft, basta adicionar o WATERMeDIA e o _WATERMeDIA: Binaries_ como dependências (veja
[Binaries e FFmpeg](#01-binaries-e-ffmpeg)) e declarar o WATERMeDIA como obrigatório no seu mod, dentro dos intervalos
de [restrições de software](PT-BR-1-Startup#11-restrições-de-software); o loader os fornece em tempo de execução.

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

Em aplicativos Java próprios ou jogos em Java, o ambiente precisa fornecer:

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

| Engine | Bibliotecas extras de runtime |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` e `lwjgl-opengl`, com os seus nativos |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` e `lwjgl-shaderc` (os shaders são compilados em tempo de execução), com os seus nativos (`lwjgl-vulkan` só tem nativos no macOS; Windows e Linux usam o Vulkan do sistema) |
| `ALEngine` | _LWJGL_ `lwjgl` e `lwjgl-openal`, com os seus nativos |
| `JFXEngine` | Um runtime do JavaFX 13+ |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Nada extra: o JDK já cobre |

- No Forge, NeoForge e Fabric, o WATERMeDIA inclui o _WATERCoNFIG_ como um JAR aninhado, e o jogo já traz as outras
  bibliotecas.
- O launcher standalone baixa as bibliotecas que faltam quando elas são necessárias, e só usa as que batem com o SHA-256
  fixado no momento do build.
- Um app que incorpora a biblioteca traz o seu próprio classpath: compilar no ambiente de desenvolvimento não quer dizer
  que uma instalação do Minecraft traga essas bibliotecas.
- O Binaries traz o _XZ_ embutido, e o WATERMeDIA traz os bindings de _JavaCPP_ e _FFmpeg_.

Os nativos do _FFmpeg_ cobrem estas plataformas; as imagens decodificam em qualquer lugar onde o Java roda.

| Arquitetura | Windows | Linux | macOS | Android |
| --- | --- | --- | --- | --- |
| x86_64 | ✅ | ✅ | ✅ | ⛔ |
| aarch64 | ⛔ | ✅ | ✅ | ⛔ |

> [!WARNING]
> Não há nativos do _FFmpeg_ para Windows em ARM64 nem para Android: as imagens continuam decodificando lá, vídeo e
> áudio não tocam, e um Binaries instalado faz a inicialização falhar, a menos que `codecs.ffmpeg.disable` esteja
> ativado.

## 0.1 BINARIES E FFMPEG
> [!IMPORTANT]
> A decodificação de vídeo por hardware precisa de uma GPU e de um driver que decodifiquem aquele codec: NVIDIA (CUDA),
> Intel (QSV), AMD (AMF), Direct3D 11 ou 12 no Windows, VideoToolbox no macOS, VAAPI, VDPAU ou DRM no Linux, ou
> [Vulkan](PT-BR-3-Playing-media#decodificação-com-vulkan). Qualquer outra coisa, ou uma GPU que não dá conta, decodifica por software, e
> `codecs.ffmpeg.hardwareAccel = false` sempre faz isso.

> [!NOTE]
> Configurável: `codecs.ffmpeg.disable`, `customPath`, `hardwareAccel`, `analyzeDuration`, `probeSize`,
> `cache` e `cacheMaxResponse`. Veja os comentários deles em `config/watermedia.toml`.

O _WATERMeDIA: Binaries_ carrega junto com o WATERMeDIA e prepara os nativos antes da rede, dos codecs e do player.

- Os clientes do Minecraft precisam dele; os servidores dedicados podem dispensá-lo, já que ali ele não prepara nada.
- Apps que incorporam a API Java também podem dispensá-lo e manter a decodificação de imagens e os resolvedores de
  plataforma que não usam nativos; eles perdem a decodificação de vídeo e as plataformas que dependem do _yt-dlp_.
- Desativar o _FFmpeg_ (`codecs.ffmpeg.disable`) pula a extração.
- O Binaries não tem API para iniciar nem desligar: os arquivos nativos continuam no lugar durante todo o processo.
- O _yt-dlp_ e o _BotGuard_ são baixados no primeiro uso e verificados antes de rodar. As propriedades de sistema
  `watermedia.ytdlp.binary` e `watermedia.botguard.binary` apontam para os seus próprios executáveis no lugar deles.

Para a sua própria build do _FFmpeg_ (uma _GPL_ com _x264_, por exemplo), coloque a pasta com as bibliotecas
compartilhadas dela em `codecs.ffmpeg.customPath`. Ela precisa de todas as bibliotecas que o WATERMeDIA carrega, de uma
mesma build do _FFmpeg_ 9: `avutil-61`, `swresample-7`, `avcodec-63`, `avformat-63`, `swscale-10` e `avfilter-12`
(arquivos `.dll` no Windows, `libavutil.so.61` ou `libavutil.61.dylib` e assim por diante nos outros). Depois ela
carrega de um destes dois jeitos:

- Só as bibliotecas: elas rodam com os bindings do _WATERMeDIA: Binaries_, então não há nada para compilar. Funciona
  no Windows e no Linux, e uma build para Windows precisa de Vulkan e de qualquer outra DLL que use no `PATH`.
- Um conjunto nativo completo: as bibliotecas mais todos os arquivos `jni*` dos bindings JavaCPP delas, compilados com
  os mesmos presets do WATERMeDIA. Ele carrega sozinho em qualquer plataforma, mesmo sem o Binaries.

Uma pasta sem alguma biblioteca ou com só parte dos arquivos `jni*` é ignorada com um aviso, e a build incluída é
carregada. Builds sem os patches de rede do WATERMeDIA recusam links que pedem cookies ou login (veja
[Confiança HTTPS e credenciais](PT-BR-2-Managing-links#25-confiança-https-e-credenciais)). O WATERMeDIA só verifica a integridade dos nativos
incluídos.

## 0.2 CONFIGURAÇÃO
> [!NOTE]
> Todo campo se explica sozinho no próprio comentário, e os valores ficam por sua conta. Cada seção deste guia lista os
> campos que a afetam.

O WATERMeDIA grava as suas configurações em `config/watermedia.toml` dentro do diretório de trabalho, com um comentário
acima de cada campo. Os valores padrão funcionam de cara, os campos lidos na inicialização valem a partir da próxima
execução, e quando um backend parece indisponível, este arquivo é o primeiro lugar para conferir.

- `codecs.*`: o _FFmpeg_, a decodificação por hardware e os decodificadores de imagem.
- `player.*`: a qualidade padrão, os caches e as listas de sites.
- `platforms.*`: conteúdo adulto, busca e contas de plataformas.
- `network.*`: o servidor de arquivos e as requisições web.
