# 3. REPRODUÇÃO DE MÍDIA

> [!NOTE]
> Configurável: `player.defaultQuality`, `player.cacheBudget`, `player.watertx.cache` e `player.watertx.texturesBudget`.
> Veja os comentários deles em `config/watermedia.toml`.

## 3.1 CRIAÇÃO E CONTROLE DE UM PLAYER

```java
MediaPlayer player = PlayerAPI.player(mrl, 0,
        () -> PlayerAPI.glEngine(renderThread, renderExecutor),
        PlayerAPI::jsEngine);
if (player == null) {
    throw new IllegalStateException("Source is unavailable or its backend failed");
}
try {
    if (!player.start()) throw new IllegalStateException("Player refused to start");
} catch (RuntimeException | Error failure) {
    player.release();
    throw failure;
}
```

`player` retorna null quando a fonte ainda está sendo buscada, o índice é inválido, o backend necessário está
indisponível ou a construção lança uma `Exception`; um `Error` é propagado. Confira o status do MRL antes de decidir
tentar de novo.

- Os suppliers só rodam quando necessário, e as imagens nunca chamam o supplier de áudio.
- Um supplier que retorna null omite aquela saída, como `() -> null` como engine gráfica para reprodução só de áudio.
- Nunca compartilhe uma engine entre players.

O `TxMediaPlayer` reproduz as imagens e animações suportadas, o `FFMediaPlayer` reproduz áudio e vídeo pelo _FFmpeg_, e
o `ServerMediaPlayer` é um relógio de sincronização sem decodificação nem engines nativas.

Os três players compartilham os mesmos controles. Os controles de reprodução retornam `true` quando a chamada teve
efeito e `false` quando foi recusada: impossível naquele momento, depois de `release()` ou com uma velocidade fora do
intervalo; as configurações de saída não retornam nada.

```java
// PLAY, PAUSE AND STOP
boolean started = player.start();                 // PLAYS FROM THE BEGINNING; ALSO RESTARTS AN ENDED, STOPPED OR FAILED PLAYER
boolean startedPaused = player.startPaused();     // THE SAME, BUT LANDS PAUSED (SAFER THAN start() FOLLOWED BY pause())
boolean paused = player.pause();                  // false WHEN ALREADY PAUSED, ENDED, STOPPED OR FAILED; WHILE LOADING IT WAITS FOR THE PIPELINE
boolean resumed = player.resume();                // false UNLESS PAUSED
boolean pauseChanged = player.pause(wantPaused);  // pause() OR resume() FROM A FLAG, SUCH AS A CHECKBOX
boolean toggled = player.togglePlay();            // PAUSES, RESUMES, OR STARTS AN ENDED OR STOPPED PLAYER AGAIN
boolean stopped = player.stop();                  // STOPPED WITH time() AT 0; false WHEN ALREADY STOPPED OR NEVER STARTED

// MOVE THROUGH THE MEDIA (MILLISECONDS, CLAMPED TO THE DURATION)
boolean sought = player.seek(15_000);             // PRECISE; ON AN ENDED OR STOPPED PLAYER IT RESTARTS PAUSED AT THE TARGET
boolean soughtQuick = player.seekQuick(15_000);   // FASTER, LESS PRECISE ON VIDEO; THE SAME AS seek() ON IMAGES
boolean skipped = player.skipTime(-10_000);       // RELATIVE TO time(); NEGATIVE GOES BACK
boolean forwarded = player.forward();             // 5 SECONDS AHEAD (1 SECOND ON ANIMATIONS)
boolean rewound = player.rewind();                // 5 SECONDS BACK (1 SECOND ON ANIMATIONS)
boolean stepped = player.nextFrame();             // ONLY WHILE PAUSED AND NOT FOLLOWING A CLOCK
boolean steppedBack = player.previousFrame();     // ONLY WHILE PAUSED AND NOT FOLLOWING A CLOCK

// PLAYBACK OPTIONS
boolean speedChanged = player.speed(1.25f);       // (0, 4]; false ON LIVE STREAMS, JAVA SOUND OR A RATE THE AUDIO ENGINE REFUSES
boolean repeatChanged = player.repeat(true);      // false ONLY AFTER release()
boolean trackChanged = player.audioTrack(track);  // SEE AUDIO TRACKS AND LANGUAGES
boolean placed = player.spatialAudio(position);   // SEE SPATIAL AUDIO; false WITHOUT A SPATIAL OPENAL ENGINE

// OUTPUT SETTINGS: ALWAYS TAKEN, SO THEY RETURN NOTHING
player.volume(50);                                // 0 TO 100, CLAMPED; MUTE NEVER CHANGES IT
player.mute(true);
player.quality(MediaQuality.HIGH);                // THE CLOSEST AVAILABLE; HOT SWITCH ON VIDEO, NEXT START ON IMAGES
player.scale(1280, 720);                          // UPLOAD SIZE CAP PER AXIS, 0 FOR NO CAP
player.lod(MediaPlayer.LodLevel.FAR);             // UPLOAD SIZE BY DISTANCE: MAX 100%, CLOSE 75%, NEAR 50%, FAR 25%, FAR_AWAY 10%
player.displayTime(10_000);                       // A STILL IMAGE ENDS AFTER THIS AND NEVER LOOPS; 0 KEEPS IT UNTIL STOPPED
player.audioLanguage("es-MX");                    // PREFERRED AUDIO LANGUAGE FROM THE NEXT START

// WHAT THE MEDIA ALLOWS: ASK BEFORE SHOWING A CONTROL
boolean playable = player.canPlay();              // FROM THE FIRST SUCCESSFUL LOAD (FROM CREATION ON A CLOCK) UNTIL IT FAILS OR IS RELEASED
boolean seekable = player.canSeek();              // false UNTIL THE SOURCE OPENS, ON LIVE STREAMS AND ON STILL IMAGES
boolean speedable = player.canSpeed();            // A PURE QUERY, SAFE FROM ANY THREAD ON EVERY FRAME
boolean live = player.live();                     // false UNTIL THE SOURCE OPENS
boolean positional = player.spatial();            // POSITIONAL AUDIO IS AVAILABLE

// WHERE IT IS
MediaPlayer.Status status = player.status();      // ALSO playing(), paused(), buffering(), ended(), error()...
long time = player.time();                        // 0 BEFORE THE FIRST FRAME, THE DURATION ONCE ENDED
long duration = player.duration();                // 0 WHEN UNKNOWN OR LIVE
int buffered = player.buffered();                 // 0 TO 100: REAL PROGRESS WHILE A VIDEO LOADS OR BUFFERS; IMAGES AND CLOCKS REPORT 100 OR 0
float fps = player.fps();                         // 0 UNTIL KNOWN
Throwable failure = player.exception();           // WHY IT LANDED IN ERROR
int width = player.width();                       // UPLOADED SIZE; sourceWidth() AND sourceHeight() GIVE THE NATIVE ONE
int height = player.height();

// DRAW: ON THE RENDER THREAD, READ FRESH ON EVERY FRAME
long texture = player.texture();                  // OPENGL TEXTURE NAME OR VULKAN VkImageView HANDLE; 0 MEANS NOTHING TO DRAW

// CLEAN UP WHEN THE HOST DROPS THE SURFACE, FAILED PLAYBACK INCLUDED
player.release();                                 // IDEMPOTENT, LEAVES status() AT STOPPED; NEVER FROM A LISTENER OR PLAYBACK THREAD
```

Chame `speed(...)` onde o contexto de áudio estiver atual: o relógio do player só segue uma taxa que a engine de áudio
aceitou. A escala e o nível de detalhe funcionam nos layouts de pixel suportados, e as engines gráficas embutidas ainda
não aceitam texturas BC comprimidas.

```java
final MediaPlayer.StatusListener playlist = new MediaPlayer.StatusListener() {
    @Override
    public void onStatus(final MediaPlayer source, final MediaPlayer.Status previous, final MediaPlayer.Status current) {
        // EVERY REAL TRANSITION, ONE AT A TIME AND IN ORDER; KEEP IT SHORT AND NEVER BLOCK
        if (current != MediaPlayer.Status.ENDED) return;
        source.onStatus(this); // ENDED, STOPPED AND ERROR CONSUME THE LISTENERS: REGISTER AGAIN TO KEEP HEARING
        source.start();        // RESTARTING HERE IS FINE; source.release() NEVER IS
    }
};
player.onStatus(playlist); // ADDING IT TWICE KEEPS IT ONCE
```

- Um listener roda na thread que provocou a mudança, seja ela qual for: uma thread de reprodução, o ticker de
  sincronização compartilhado, ou quem chamou `status()`, `time()` ou `texture()` em players de imagem cujo relógio
  resolve o fim sob demanda.
- Ele nunca roda enquanto o player segura um dos seus locks, nem numa thread de reprodução pela qual `release()` está
  esperando. `release()` entrega o seu `STOPPED` quando termina e as engines já foram liberadas, então nada do player
  continua pendente quando esse callback roda.

| Estado do player | Significado |
| --- | --- |
| `WAITING` | Criado e esperando as condições de inicialização. |
| `LOADING` | Carregando ou preparando a mídia. |
| `BUFFERING` | Esperando dados suficientes para continuar. |
| `PLAYING` | Reproduzindo a mídia. |
| `PAUSED` | Pausado e pronto para continuar. |
| `STOPPED` | Parado e pronto para começar do início. |
| `ENDED` | Chegou ao fim da mídia. |
| `ERROR` | A reprodução encontrou uma falha. |

`Status.allows(next)` diz se uma pausa, retomada, buffering, fim, parada ou falha pode levar um status direto para
`next`. Iniciar, fazer seek e reiniciar seguem caminhos próprios: um player só sai de `LOADING` quando o pipeline dele
abre (ou quando ele para ou falha), um seek em `ENDED` ou `STOPPED` o reinicia, e `STOPPED` não permite nenhuma mudança
direta.

## 3.2 FAIXAS DE ÁUDIO E IDIOMAS

Vídeos dublados e arquivos com vários streams de áudio tocam o áudio original (ou padrão), a menos que você peça outra
coisa. As plataformas listam as faixas de áudio separadas de uma fonte com a original primeiro, e dentro de um arquivo
ou de um stream HLS vence o stream marcado como padrão.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- A ordem de escolha é: a sua escolha em `audioTrack(...)`, depois `audioLanguage(...)`, depois a original (a primeira
  faixa separada) ou, sem faixas separadas, o stream padrão do arquivo, e por fim o primeiro. Uma tag de idioma combina
  primeiro com a mesma tag, depois com o mesmo idioma, então `es-MX` aceita `es-419`, `es` ou o `spa` que um arquivo
  trouxer. Não existe idioma automático: sem `audioLanguage(...)` toca a original, nunca uma dublagem automática.
- `audioTracks()` lista um `AudioTrack(track, stream, name, lang)` por stream de áudio: primeiro os da entrada
  principal, depois cada faixa separada de `source().audioTracks()`. `track` é `AudioTrack.MAIN` ou o índice da faixa
  separada, e `stream` é o índice do stream do _FFmpeg_ dentro dela.
- Uma faixa separada que ainda não tocou aparece como uma entrada `provisional()` (`stream` é -1) montada com o nome e o
  idioma da plataforma, então listar nunca abre todas as dublagens de antemão. Quando ela toca, os streams reais dela
  tomam o seu lugar. A lista é um snapshot imutável que qualquer thread pode ler.
- `audioTrack(track)` retorna `true` quando a escolha mudou. Um player em execução reconstrói o pipeline no tempo atual
  (uma transmissão ao vivo reinicia no ponto mais recente), e a escolha sobrevive a trocas de qualidade e reinícios.
  `audioTrack()` retorna o que está tocando agora. Os players de imagem e de servidor, e os players sem engine de áudio,
  não listam nada.

## 3.3 ESCOLHA DE ENGINES

O desenvolvimento em Vulkan vem primeiro; o OpenGL continua suportado como backend secundário. As decisões de backend
ficam na sua camada de renderização.

| Factory | Obrigação do host |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | O executor roda as tarefas na thread dona do contexto OpenGL e continua sendo processado a cada frame enquanto a reprodução ou a liberação puderem esperar por ele, e mais uma vez depois de `release()` também. Com os dois argumentos null, a thread que chama precisa ser dona do contexto. Nunca mova uma engine entre contextos. |
| `PlayerAPI.vkEngine(context)` | Forneça um `VKContext` cujos objetos Vulkan e mecanismo de descarte durem mais que a engine: segure o `queueLock()` em volta dos seus próprios submits e presents, e rode os callbacks de `retire(...)` quando os seus frames em andamento terminarem (todos eles quando o dispositivo for embora). Para decodificar vídeo na GPU, veja [Decodificação com Vulkan](#decodificação-com-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Pinte a imagem publicada a partir da UI AWT/Swing; passe o callback opcional para a thread da UI quando for preciso. |
| `PlayerAPI.jfxEngine(onFrame)` | Precisa de um runtime do JavaFX 13+; vincule a imagem da engine à sua UI. Sem ele, a factory lança `IllegalStateException` em vez de um erro de linkage. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captura os frames enviados a ela sem um contexto gráfico, útil para testes e processamento de imagem. Como toda engine e todo player de mídia, ela só existe num cliente; um servidor dedicado só pode criar relógios `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | O contexto OpenAL já está atual e continua válido nas threads que fazem o trabalho de áudio. |
| `PlayerAPI.alEngine(true)` | O mesmo contrato do OpenAL, tocando por sinks mono posicionais (pares estéreo e alto-falantes extras). |
| `PlayerAPI.jsEngine()` | Há um dispositivo e uma linha do Java Sound disponíveis; sem áudio posicional. |

> [!IMPORTANT]
> **OpenGL:** converter vídeo YUV e em tons de cinza na GPU precisa do OpenGL 3.2 core (GLSL 150); sem ele, os frames
> são convertidos para BGRA na CPU. Fazer o upload direto da thread de decodificação precisa do OpenGL 4.4 ou de
> `ARB_buffer_storage`; drivers mais antigos fazem o upload na thread de renderização por dois pixel buffers.

> [!IMPORTANT]
> **Vulkan:** `queue()` precisa aceitar trabalho de compute e de transferência.
> - **Zero copy:** os planos decodificados chegam à GPU sem cópia pela CPU quando o dispositivo ativa
>   `VK_EXT_external_memory_host` (`hostImportSupported()` retorna true) e o buffer do plano está alinhado a
>   `minImportedHostPointerAlignment()`; caso contrário, o plano é copiado por um staging buffer.
> - **Conversão YUV por hardware:** frames SDR de 8 bits NV12 e YUV 4:2:0, 4:2:2 e 4:4:4 com tamanhos pares e sem
>   primárias BT.2020 são convertidos no hardware do sampler quando o dispositivo ativa `samplerYcbcrConversion` (Vulkan
>   1.1, `ycbcrSampler()` retorna true); todos os outros layouts usam um passo de compute.
> - **Layouts:** além de BGRA, RGBA, YUYV e UYVY de 8 bits, um layout precisa de formatos de plano que suportem
>   sampling, filtragem linear e escritas de transferência, ou cai no fallback para BGRA. RGB sempre cai no fallback.
> - **Decodificação na GPU:** veja [Decodificação com Vulkan](#decodificação-com-vulkan).

As classes base das engines são seladas: a sua integração fornece contextos e executores do host, não implementações
próprias de engine. As engines gerenciam os seus próprios recursos de reprodução, incluindo texturas, fontes de áudio e
buffers.

Toda engine segue um mesmo ciclo de vida:

- `release()` é idempotente, nunca pode rodar ao mesmo tempo que o player que alimenta a engine, e a deixa inerte:
  `released()` é true e `texture()` retorna 0.
- O player confere `supports(format, bits)` antes do upload e usa BGRA de 8 bits como fallback quando a engine recusa um
  layout.
- Os uploads nunca lançam exceção: uma falha do driver descarta o frame com um único erro registrado no log, e o último
  frame continua na tela.
- As engines de software e headless expõem um sentinela diferente de zero em vez de um handle da GPU, então só compare o
  handle com 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` e `frameBytes` medem cada plano do `format()`, `width()`,
  `height()` e `bits()` de uma engine, por exemplo para calcular o orçamento de memória dela. Planos com subamostragem
  arredondam para cima como o _FFmpeg_, então tamanhos ímpares mantêm a última coluna e a última linha de croma.

Tratamento de cor:

- As engines OpenGL e Vulkan convertem YUV com a matriz (BT.601, BT.709 ou BT.2020), o range e a posição de croma que
  cada vídeo declara. Quando ele não declara nada, elas deduzem como o _mpv_: BT.601 para frames SD (com menos de 1280
  pixels de largura e até 576 linhas de altura), BT.709 nos outros casos.
- HDR PQ e HLG aparece como SDR, com as cores BT.2020 mapeadas para BT.709 e os realces comprimidos para que um pico de
  1000 nits chegue ao branco.
- As engines num mesmo contexto OpenGL ou dispositivo Vulkan montam essa conversão uma vez e a compartilham. Ela vai
  embora com o trabalho de liberação da última engine (a tarefa que `release()` coloca na fila do executor de
  renderização do OpenGL, ou os callbacks de `VKContext.retire`), então libere todas as engines e deixe esse trabalho
  rodar antes de destruir o contexto ou o dispositivo.
- As engines de software recebem BGRA que o _FFmpeg_ converte com a matriz e o range declarados, sem tone mapping de
  HDR.

O OpenAL precisa do seu contexto original atual em toda thread que conduz o player, incluindo o ticker de sincronização.
A engine Java Sound serializa as suas próprias chamadas, então não precisa de lock extra, e reabre uma linha maior
quando um bloco de áudio passa do buffer da linha, descartando o que a linha antiga ainda tinha.

> [!IMPORTANT]
> **OpenAL:** áudio de 4, 6, 7 e 8 canais precisa de `AL_EXT_MCFORMATS` numa engine comum (as engines espaciais juntam
> tudo em estéreo), amostras float e double mono e estéreo precisam de `AL_EXT_FLOAT32` e `AL_EXT_DOUBLE` (o float
> surround vem com `AL_EXT_MCFORMATS`), e um relógio que leve em conta a latência de saída do dispositivo precisa de
> `AL_SOFT_source_latency`; sem elas, o áudio é convertido para o que o dispositivo toca. Os
> [processadores de ambiente](#processadores-de-ambiente) que usam EFX precisam de `ALC_EXT_EFX`.

O app standalone (abrindo o JAR do WATERMeDIA) renderiza com Vulkan, a menos que o usuário escolha OpenGL; quando o
Vulkan não está disponível, ele roda aquela execução em OpenGL e mantém a escolha salva. `-Dwatermedia.engine=opengl` ou
`-Dwatermedia.engine=vulkan` substitui a engine em uma execução sem salvar. O app guarda a sua engine, a escala da
interface (`0` segue o monitor; caso contrário, um fator de 1 a 3 em passos de 0.25, exibido em Settings como `Auto`,
`x1.0`, `x1.25` e assim por diante), o efeito CRT e o som de clique em `config/app.properties` dentro do seu diretório
de trabalho.

### Decodificação com Vulkan

Por padrão, `VKContext.deviceInfo()` retorna null e os vídeos são decodificados em outro lugar e depois enviados da RAM.
Sobrescreva-o com o jeito como o seu dispositivo foi criado (a cadeia de features passada para `vkCreateDevice`, mantida
alocada e sem mudanças enquanto o dispositivo existir, além das extensões de instância e de dispositivo ativadas e das
filas criadas por família) e o _FFmpeg_ decodifica H.264, H.265 e AV1 com Vulkan Video, enquanto a engine faz o sampling
das imagens decodificadas sem passar pela RAM.

> [!IMPORTANT]
> A decodificação com Vulkan precisa de:
> - Uma instância e um dispositivo Vulkan 1.3 com `timelineSemaphore` e `synchronization2` ativados.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` e a extensão de decodificação de cada codec a acelerar:
>   `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` ou `VK_KHR_video_decode_av1`.
> - Filas sobrando no seu dispositivo, ou as extensões de memória e semáforo externos para um gêmeo, ambos descritos
>   abaixo.
> - Nativos com Vulkan Video (`CodecsAPI.vulkanDecode()` retorna true) e `codecs.ffmpeg.hardwareAccel` ativado.

Então o _FFmpeg_ decodifica em um de dois lugares:

- **O seu dispositivo**, quando ele também tem filas que o _FFmpeg_ pode tomar para si: uma fila capaz de compute (que
  também aceita transferências) diferente de `queue()`, mais uma fila de decodificação de vídeo, com `queue()` criada
  por último em `queueFamily()`. Todas as outras filas de todas as famílias vão para o _FFmpeg_, que faz submits nelas a
  partir das suas próprias threads, então enquanto existirem players você nunca toca nessas filas nem chama
  `vkDeviceWaitIdle`; espere na sua própria fila em vez disso (`vkQueueWaitIdle` sob o `queueLock()`).
- **Um gêmeo**, quando o seu dispositivo não tem essas filas, mas ativa `VK_KHR_external_memory_win32` e
  `VK_KHR_external_semaphore_win32` no Windows, ou `VK_KHR_external_memory_fd` e `VK_KHR_external_semaphore_fd` nos
  outros sistemas. A engine cria um segundo dispositivo na mesma GPU com a sua cadeia de features e as suas extensões, o
  _FFmpeg_ decodifica lá, e a engine importa cada imagem decodificada para o seu dispositivo. As suas filas continuam só
  suas.

Em qualquer um dos casos, libere todos os players antes de destruir o dispositivo ou a instância dele: o _FFmpeg_ os
usa, incluindo o gêmeo, até o último decodificador dele acabar.

> [!IMPORTANT]
> Vídeos 4:2:2, 4:4:4 e de 12 bits só decodificam na GPU pela _libplacebo_, que transforma todo layout decodificado em
> RGBA SDR (com tone mapping do HDR). Ela precisa de `hostQueryReset`, `runtimeDescriptorArray`,
> `shaderStorageImageArrayNonUniformIndexing` e `maintenance4` no dispositivo de decodificação e, no seu próprio
> dispositivo, de uma segunda fila em `queueFamily()`; um gêmeo ativa essas features sozinho quando a GPU as tem. Sem a
> _libplacebo_, só streams 4:2:0 (de 8 e 10 bits) decodificam na GPU, e a engine os converte com os seus próprios
> shaders.

## 3.4 ÁUDIO ESPACIAL

Crie uma engine OpenAL com `PlayerAPI.alEngine(true)` antes de montar o player. O modo espacial fica fixo durante toda a
vida da engine: o _FFmpeg_ junta as fontes estéreo e surround em estéreo (o canal central chega aos dois lados, fontes
mono continuam mono) e a engine as toca por sinks, que são fontes mono posicionais. A factory comum `alEngine()` toca
todos os canais numa única fonte seca e relativa ao listener, embora layouts que o dispositivo não consegue tocar ainda
possam ser convertidos para a quantidade de canais mais próxima. O Java Sound retorna `false` nas atualizações espaciais
e não expõe nenhuma fonte nativa.

A engine começa com um sink, o primário, tocando áudio `Mix.MONO` seco e relativo ao listener. Passe um estado
`SpatialAudio` para posicioná-lo no mundo, ou `null` para voltar à reprodução seca e relativa ao listener. Volume, mudo,
velocidade, pausa e o acompanhamento do relógio (`sync`) não dependem das configurações espaciais e chegam a todos os
sinks.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Crie a engine, atualize e libere no executor de som do host, com o contexto OpenAL original atual. O host é dono do
dispositivo, do contexto e do listener, e eles precisam durar mais que todos os players que os usam.

- O `FFMediaPlayer` usa threads de reprodução privadas e, como a reprodução comum do `ALEngine`, atualmente precisa que
  o contexto da fonte seja o contexto atual do processo nessas threads. Hosts que expõem o seu contexto de áudio só por
  binding local de thread não são suportados: fazer o binding só na thread de som de quem chama não basta.
- As operações nativas da engine rejeitam um contexto diferente ou ausente; elas nunca trocam nem recriam o contexto do
  host.
- Libere os players antes de recarregar um dispositivo e depois crie engines novas no novo contexto.
- `FFMediaPlayer.release()` interrompe o pipeline de reprodução e espera ele terminar antes de apagar a fonte de áudio;
  rode antes de o contexto ser destruído, nunca como callback desse pipeline.

O `SpatialAudio` valida posições finitas que caibam nos floats do OpenAL, `0 < referenceDistance < maxDistance` e um
rolloff finito e não negativo; rolloff zero desliga a atenuação por distância. O modelo de distância do host decide como
esses parâmetros atenuam o áudio, e a API nunca mexe no modelo de distância global, no listener nem na velocidade da
fonte, então `maxDistance` não é um raio de silêncio universal em todos os modelos do OpenAL.

### Sinks: pares estéreo e alto-falantes extras

Uma única decodificação alimenta todos os sinks de uma engine espacial, então uma imagem estéreo ou um alto-falante
colocado em outro lugar não custa um segundo download nem uma segunda decodificação. Cada sink toca um `ALEngine.Mix` do
áudio decodificado: `LEFT`, `RIGHT` ou `MONO` (a média dos dois). Uma fonte mono toca as mesmas amostras em todas as
mixagens, então um par estéreo nunca fica mudo com mídia mono.

```java
// A STEREO PICTURE: THE PRIMARY TURNS INTO THE LEFT EDGE AND A NEW SINK PLAYS THE RIGHT ONE
final ALEngine.Sink left = player.sinks().get(0);
left.mix(ALEngine.Mix.LEFT);
final ALEngine.Sink right = player.addSink(ALEngine.Mix.RIGHT);
left.spatialAudio(new SpatialAudio(leftX, y, z, 8.0f, 64.0f, 1.0f, false, environment));
right.spatialAudio(new SpatialAudio(rightX, y, z, 8.0f, 64.0f, 1.0f, false, environment));

// A SPEAKER BLOCK: ONE MORE SINK AT ITS OWN POSITION, RELEASED WHEN THE BLOCK GOES AWAY
final ALEngine.Sink speaker = player.addSink(ALEngine.Mix.MONO);
speaker.spatialAudio(new SpatialAudio(speakerX, speakerY, speakerZ, 8.0f, 64.0f, 1.0f, false, environment));
speaker.release();
```

- O sink primário é dono de `player.audioSource()`. Ele conduz o relógio da mídia e vive tanto quanto a engine; o
  `release()` dele retorna `false`. `player.sinks()` lista o primário primeiro, e `sinks()` e `addSink(...)` devolvem
  uma lista vazia ou `null` sem uma engine OpenAL espacial.
- Todos os sinks enfileiram as mesmas amostras, e play, pause, flush, velocidade e volume rodam como um único lote em
  todos eles, então um par estéreo fica alinhado amostra por amostra. Adicionar um sink durante a reprodução, ou trocar
  uma mixagem em mídia estéreo, reconstrói todas as filas na amostra do primário, o que pausa os sinks por mais ou menos
  uma atualização do mixer.
- Cada sink tem o seu próprio `spatialAudio(...)`: o adaptador de ambiente recebe a fonte daquele sink em `process` e
  `reset`, e `sink.release()` faz o reset dele antes de apagar a fonte. Liberar o player libera todos os sinks.
- Adicione, altere e libere sinks no executor de som do host com o contexto da engine atual, como em qualquer outra
  atualização espacial. As consultas deles (`source()`, `mix()`, `spatialAudio()`, `released()`) não precisam de
  contexto.
- Um host pode adotar a fonte de um sink no seu próprio sistema de som e escrever o ganho, o pitch e a posição dela, mas
  nunca pode tocar, enfileirar, desenfileirar ou apagar essa fonte: a engine é dona do transporte e dos buffers dela. Um
  sink novo começa com o ganho e o pitch atuais da engine.

### Processadores de ambiente

O último argumento de `SpatialAudio` é um `SpatialAudio.Environment` opcional que aplica os seus próprios efeitos, como
oclusão ou reverb, a cada fonte OpenAL. É a porta de entrada para mods de som espacial: escreva um pequeno adaptador no
seu mod que repasse cada fonte para eles, e carregue-o só quando esse mod estiver presente.

```java
final SpatialAudio.Environment environment = new SpatialAudio.Environment() {
    @Override
    public void process(final int source, final SpatialAudio audio) {
        // EVERY spatialAudio(...) UPDATE: APPLY YOUR WHOLE ENVIRONMENT (EFX FILTERS AND SENDS) TO source
    }

    @Override
    public void reset(final int source) {
        // THE PROCESSOR IS REPLACED, REMOVED OR THE SINK IS RELEASED: REMOVE YOUR EFFECTS FROM source
    }
};
player.spatialAudio(new SpatialAudio(x, y, z, 8.0f, 64.0f, 1.0f, false, environment));
```

- Mantenha uma única instância estável do processador entre as atualizações, e chame `spatialAudio(...)` a partir do
  executor de som do host com o contexto atual.
- Cada atualização restaura a posição original no mundo e limpa os filtros e envios auxiliares anteriores da fonte antes
  de chamar `process`, então um processador pode mover `AL_POSITION` e precisa aplicar o ambiente completo em toda
  chamada.
- Limite a frequência das atualizações no host em vez de retornar antes da hora dentro do processador, e distribua
  muitos players entre os ticks.
- A engine apaga só a sua própria fonte e os seus buffers, nunca os filtros ou os slots de efeito do processador.
- Se `process` ou `reset` lançar exceção, os efeitos da fonte são limpos e a exceção é propagada; um `reset` que falha
  não consegue impedir que a fonte seja apagada durante a liberação.
- `auxOnly = true` pede ao processador uma saída só refletida; isso não silencia o caminho direto por si só, então deixe
  o player no mudo quando precisar de silêncio total.
- O processador só roda durante as suas atualizações explícitas, nunca a partir do loop de decodificação ou de
  reprodução do _FFmpeg_. O posicionamento básico funciona sem EFX; um processador que usa EFX precisa de um dispositivo
  que o exponha.

### Verificação

O `SpatialAudioTest` cobre a rejeição de argumentos inválidos, as coordenadas e a atenuação reais das fontes OpenAL, a
restauração da origem nos callbacks, a limpeza de efeitos, o tratamento de exceções, contextos que não batem e chamadas
tardias depois da liberação. Ele também gera um WAV estéreo e o toca pelo `FFMediaPlayer`, conferindo que a
decodificação estéreo chega a todos os sinks como PCM mono em buffers OpenAL reais. O `ALSinkTest` cobre o conjunto de
sinks, as mixagens em todos os tipos de amostra, os controles em lote, o backpressure, os sinks que entram na amostra do
primário e a recuperação de underrun. Os testes de dispositivo precisam de um dispositivo de saída OpenAL, e os casos de
decodificação também precisam dos nativos do _FFmpeg_.

## 3.5 REPRODUÇÃO SINCRONIZADA

`PlayerAPI.serverPlayer()` monta um `ServerMediaPlayer`, um relógio sem mídia nem engines que roda em qualquer um dos
lados. Ele cuida da matemática do tempo: início, pausa, seek, velocidade, repetição e a volta do loop ou a transição
para `ENDED` rodam no relógio do sistema, e toda mudança bem-sucedida incrementa `revision()`. O host cuida de todo o
resto: quem pode conduzir o relógio, como os snapshots dele chegam aos clientes e onde a posição dele é salva. Engines e
players não têm construtores públicos: toda instância vem da `PlayerAPI`.

```java
ServerMediaPlayer clock = PlayerAPI.serverPlayer();
clock.syncDuration(durationMs);
clock.start();
// ON EVERY SERVER TICK: SEND clock.snapshot() WITH YOUR OWN PACKET WHEN clock.revision() MOVED
MediaPlayer player = PlayerAPI.player(mrl, gfxSupplier, sfxSupplier);
player.sync(snapshot); // ON THE CLIENT, FOR EVERY SNAPSHOT RECEIVED
```

Um player que recebe um snapshot por `sync(PlayerState)` (ou `sync(ByteBuffer)` para a forma codificada) passa a seguir
o relógio a partir daí. A cada 50 ms ele:

- Espelha o status do snapshot: início, pausa e parada. Um snapshot `BUFFERING`, que só um snapshot montado à mão traz,
  segura como uma pausa.
- Adota a repetição e a velocidade dele.
- Puxa a reprodução de volta com um `seekQuick` de frequência limitada quando `drift()` passa de `tolerance(ms)` (um
  segundo por padrão).

O último snapshot recebido sempre vence, então envie-os na ordem em que o relógio os produziu. `authority()` retorna
esse snapshot, `authorityTime()` extrapola onde o relógio está agora e `following()` diz se um player está seguindo um.
A correção nunca ajusta a velocidade de reprodução; ela é pulada enquanto o player carrega ou faz buffering e pega o
caminho mais curto ao redor do limite do loop em mídia que se repete.

Um controle chamado num player que está seguindo é aplicado na hora e desfeito pelo próximo tick que discordar, então
encaminhe os controles do usuário para o relógio pelos seus próprios pacotes e deixe o snapshot levar o resultado.
Avançar frame a frame é recusado enquanto ele segue, e volume, mudo, escala e áudio espacial sempre ficam locais.

O relógio segura a posição (zero depois de `start()`) até `syncDuration(ms)` ou `live(true)` dizer em qual linha do
tempo ele roda. Informe a duração uma vez a partir de um cliente que abriu a fonte (o primeiro valor positivo vale por
toda a vida do relógio, e valores diferentes depois são ignorados), e restaure uma posição salva com `syncTime(ms)`
depois de iniciar o relógio, já que `start()` recomeça do zero. `canSeek()` é false e `seek(...)` retorna `false` até
que uma duração seja conhecida, e sempre numa sessão ao vivo. `release()` congela a posição e deixa o relógio em
`STOPPED` com uma nova revisão, então salve e envie esse último snapshot antes de descartá-lo, senão os players
continuam extrapolando o anterior. Libere cada player quando a sessão do host dele terminar.

### Formato do snapshot

`MediaPlayer.PlayerState` é um record big-endian fixo de 27 bytes (versão, revisão, status, tempo, duração, velocidade,
flags). `PlayerState.read(ByteBuffer)` consome só esses bytes e deixa os dados seguintes para o seu transporte; a ordem
de bytes do próprio buffer não importa, e um payload rejeitado deixa a posição intacta. Confira quem enviou um snapshot
no seu transporte: a biblioteca nunca identifica os peers.
