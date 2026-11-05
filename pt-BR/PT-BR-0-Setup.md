# 0. INSTALAÇÃO

Em ambientes Minecraft nada daqui é necessário, a não ser seguir o intervalo de versões do jar: adicione o WATERMeDIA
como dependência de compilação, declare-o como dependência obrigatória do seu mod dentro dos intervalos listados em
[restrições de software](PT-BR-1-Startup#11-restrições-de-software), e o loader o fornece em tempo de execução. Os clientes também
precisam do _WATERMeDIA: Binaries_ instalado (veja [Binaries e FFmpeg](#01-binaries-e-ffmpeg)).

```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compileOnly "com.github.SrRapero720:watermedia:$watermedia_version" // A RELEASE TAG, SUCH AS 3.0.0
}
```

Em aplicativos Java próprios ou jogos em Java, o ambiente precisa fornecer:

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

| Engine | Bibliotecas extras de runtime |
| --- | --- |
| `GLEngine` | _LWJGL_ `lwjgl` e `lwjgl-opengl`, com os seus nativos |
| `VKEngine` | _LWJGL_ `lwjgl`, `lwjgl-vulkan` e `lwjgl-shaderc` (os shaders são compilados em tempo de execução), com os seus nativos (`lwjgl-vulkan` só tem nativos no macOS; Windows e Linux usam o Vulkan do sistema) |
| `ALEngine` | _LWJGL_ `lwjgl` e `lwjgl-openal`, com os seus nativos |
| `JFXEngine` | Um runtime do JavaFX 13+ |
| `AWTEngine`, `JSEngine`, `HeadlessGFXEngine` | Nada extra: o JDK já cobre |

- No Forge, NeoForge e Fabric, o WATERMeDIA inclui o _WATERCoNFIG_ como um JAR aninhado, e o jogo já traz as outras
  bibliotecas.
- O launcher standalone extrai esse JAR para um arquivo temporário, adiciona-o ao classpath da JVM relançada e baixa as
  outras bibliotecas de runtime da sua lista conforme forem necessárias; uma biblioteca em cache ou baixada só entra no
  classpath quando bate com o SHA-256 fixado no momento do build.
- Um app que incorpora a biblioteca traz o seu próprio classpath. Dependências de desenvolvimento do Gradle não provam
  que uma instalação do Minecraft traz as outras bibliotecas.
- O JAR do Binaries embute e realoca a sua dependência _XZ_, e o JAR do WATERMeDIA carrega os seus bindings de _JavaCPP_
  e _FFmpeg_.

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
> `trackPacketReads`, `cache` e `cacheMaxResponse`. Veja os comentários deles em `config/watermedia.toml`.

O _WATERMeDIA: Binaries_ precisa do WATERMeDIA e carrega junto com ele, preparando os nativos logo depois da
configuração e antes dos módulos de rede, codecs e player.

- Os clientes do Minecraft precisam dele; os servidores dedicados podem dispensá-lo, já que ali ele não prepara nada.
- Apps que incorporam a API Java também podem dispensá-lo e manter a decodificação de imagens e os resolvedores de
  plataforma que não usam nativos; eles perdem a decodificação de vídeo e as plataformas que dependem do _yt-dlp_.
- Desativar o _FFmpeg_ (`codecs.ffmpeg.disable`) pula a extração.
- Os caminhos dos nativos ficam publicados durante toda a vida do processo, e não existe uma API separada para iniciar
  ou desligar o Binaries.
- O _yt-dlp_ e o _BotGuard_ são baixados no primeiro uso e verificados antes de rodar. As propriedades de sistema
  `watermedia.ytdlp.binary` e `watermedia.botguard.binary` apontam para os seus próprios executáveis no lugar deles.

As builds personalizadas do _FFmpeg_ vão em `codecs.ffmpeg.customPath`: uma pasta com as bibliotecas nativas, não um
programa `ffmpeg.exe`. Elas podem usar GPL, LGPL ou qualquer outra licença e versão declaradas: o loader verifica as
capacidades nativas exigidas, não uma lista de versões ou licenças permitidas, e só verifica a integridade dos nativos
incluídos. Mesmo assim, elas precisam de bindings JNI compatíveis com a API Java que o WATERMeDIA usa, além do suporte a
TLS da build incluída (veja [Confiança HTTPS e credenciais](PT-BR-2-Managing-links#25-confiança-https-e-credenciais)).

## 0.2 CONFIGURAÇÃO

> [!NOTE]
> Todo campo é configurável e se descreve sozinho: o comentário dele em `config/watermedia.toml` é a documentação de
> como ele funciona, e os valores são decisão sua. Cada seção deste guia lista os campos que a afetam.

O WATERMeDIA grava as suas configurações em `config/watermedia.toml` dentro do diretório de trabalho, com um comentário
acima de cada campo. Os valores padrão funcionam de cara, os campos lidos na inicialização valem a partir da próxima
execução, e quando um backend parece indisponível, este arquivo é o primeiro lugar para conferir.

- `codecs.*`: o _FFmpeg_, a decodificação por hardware e os decodificadores de imagem.
- `player.*`: a qualidade padrão e os caches.
- `platforms.*`: conteúdo adulto, busca e contas de plataformas.
- `network.*`: o servidor de arquivos e as requisições web.
