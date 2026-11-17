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

`player` retorna null quando a fonte ainda está sendo resolvida, o índice não existe, o backend está faltando ou a
construção lança uma `Exception` (já um `Error` é propagado). Confira o status do MRL antes de tentar de novo. Aqui as
listas de sites são verificadas outra vez, então um link que elas já recusem deixa o MRL em `BLOCKED`.

- Os suppliers só rodam quando necessário, e as imagens nunca chamam o supplier de áudio.
- Um supplier que retorna null omite aquela saída, como `() -> null` como engine gráfica para reprodução só de áudio.
- Nunca compartilhe uma engine entre players.

O `TxMediaPlayer` reproduz as imagens e animações suportadas, o `FFMediaPlayer` reproduz áudio e vídeo pelo _FFmpeg_, e
o `ServerMediaPlayer` é um relógio de sincronização sem decodificação nem engines nativas.

Os três players compartilham os controles: eles retornam `true` quando a chamada teve efeito e `false` quando foi
recusada (impossível naquele momento, já liberado ou com uma velocidade fora do intervalo). As configurações de saída
não retornam nada.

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

Chame `speed(...)` com o contexto de áudio atual: o relógio só adota uma taxa que a engine de áudio aceitou. As engines
gráficas embutidas ainda não aceitam texturas BC comprimidas.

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

- Um listener roda na thread que provocou a mudança: uma thread de reprodução, o ticker de sincronização ou, em imagens,
  quem chamar `status()`, `time()` ou `texture()`.
- Ele nunca roda enquanto o player segura um lock, nem numa thread pela qual `release()` está esperando. O `STOPPED` de
  `release()` chega quando tudo já foi liberado, incluindo as engines.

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

`Status.allows(next)` diz se uma pausa, retomada, buffering, fim, parada ou falha pode levar direto para `next`.
Iniciar, fazer seek e reiniciar seguem regras próprias: `LOADING` termina quando o pipeline abre (ou numa parada ou
falha), um seek em `ENDED` ou `STOPPED` reinicia, e `STOPPED` não tem mudança direta.

## 3.2 FAIXAS DE ÁUDIO E IDIOMAS
Vídeos dublados e arquivos com vários streams de áudio tocam o áudio original (ou o padrão do arquivo), a menos que você
peça outro.

```java
player.audioLanguage("es-MX"); // PREFERRED FROM THE NEXT START; null CLEARS IT
for (final MediaPlayer.AudioTrack track: player.audioTracks()) {
    if ("es".equals(track.lang())) player.audioTrack(track); // SWITCHES RIGHT AWAY ON A RUNNING PLAYER
}
```

- A ordem de escolha é: o que você pediu com `audioTrack(...)`, depois `audioLanguage(...)`, depois a original (ou o
  stream padrão do arquivo) e, se não houver, o primeiro. `es-MX` escolhe `es-MX` primeiro, depois `es-419`, `es` ou
  `spa`. Sem `audioLanguage(...)` toca a original, nunca uma dublagem automática.
- `audioTracks()` lista um `AudioTrack(track, stream, name, lang)` por stream: primeiro os do arquivo principal, depois
  os de cada faixa separada. `track` é `AudioTrack.MAIN` ou o índice da faixa separada, e `stream` é o índice do
  _FFmpeg_ dentro dela.
- Uma faixa separada que ainda não tocou aparece como uma entrada `provisional()` (`stream` é -1) com o nome e o idioma
  da plataforma, então listar não abre todas as dublagens. Quando ela toca, os streams reais dela tomam o seu lugar. A
  lista é imutável e qualquer thread pode lê-la.
- `audioTrack(track)` retorna `true` quando a escolha mudou. Um player em execução reconstrói o pipeline no tempo atual
  (uma transmissão ao vivo pula para o ponto mais recente), e a escolha sobrevive a trocas de qualidade e reinícios.
  `audioTrack()` retorna o que está tocando agora. Os players de imagem, de servidor e sem áudio não listam nada.

## 3.3 ESCOLHA DE ENGINES
O Vulkan vem primeiro e o OpenGL continua suportado. Qual backend usar é decisão da sua camada de renderização.

| Factory | Obrigação do host |
| --- | --- |
| `PlayerAPI.glEngine(renderThread, executor)` | O executor roda na thread do contexto OpenGL: execute as tarefas dele a cada frame, e mais uma vez depois de `release()`. Com os dois argumentos null, a thread que chama precisa ser dona do contexto. Nunca mova uma engine entre contextos. |
| `PlayerAPI.vkEngine(context)` | Passe um `VKContext` que dure mais que a engine: segure o `queueLock()` em volta dos seus submits e presents, e rode os callbacks de `retire(...)` quando os seus frames em andamento terminarem (todos eles se o dispositivo for embora). Para decodificar na GPU, veja [Decodificação com Vulkan](#decodificação-com-vulkan). |
| `PlayerAPI.awtEngine(onFrame)` | Pinte a imagem publicada a partir da UI AWT/Swing; passe o callback opcional para a thread da UI quando for preciso. |
| `PlayerAPI.jfxEngine(onFrame)` | Precisa de um runtime do JavaFX 13+; vincule a imagem da engine à sua UI. Sem ele, a factory lança `IllegalStateException` em vez de um erro de linkage. |
| `PlayerAPI.headlessEngine()` / `headlessEngine(preload)` | Captura frames sem um contexto gráfico, útil para testes e processamento de imagem. Como toda engine, ela só existe nos clientes; um servidor dedicado só cria relógios `ServerMediaPlayer`. |
| `PlayerAPI.alEngine()` | O contexto OpenAL precisa estar atual nas threads de áudio. |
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

As engines são seladas: você traz os contextos e os executores, não engines próprias. Cada engine gerencia as suas
texturas, fontes de áudio e buffers.

Toda engine segue o mesmo ciclo de vida:

- `release()` é idempotente, nunca pode rodar ao mesmo tempo que o player que a alimenta, e deixa a engine inerte:
  `released()` é true e `texture()` retorna 0.
- O player confere `supports(format, bits)` antes do upload e usa BGRA de 8 bits como fallback quando a engine recusa um
  layout.
- Os uploads nunca lançam exceção: uma falha do driver descarta o frame com um único erro registrado no log, e o último
  frame continua na tela.
- As engines de software e headless expõem um sentinela diferente de zero em vez de um handle da GPU, então só compare o
  handle com 0.
- `PixelFormat.planeWidth`, `planeHeight`, `texelBytes` e `frameBytes` medem cada plano de uma engine, por exemplo para
  saber quanta memória ela usa. Eles arredondam para cima como o _FFmpeg_, então tamanhos ímpares não perdem croma.

Tratamento de cor:

- As engines OpenGL e Vulkan convertem YUV com a matriz (BT.601, BT.709 ou BT.2020), o range e a posição de croma que
  cada vídeo declara. Quando ele não declara nada, elas deduzem como o _mpv_: BT.601 para frames SD (com menos de 1280
  pixels de largura e até 576 linhas de altura), BT.709 nos outros casos.
- HDR PQ e HLG aparece como SDR, com as cores BT.2020 mapeadas para BT.709 e os realces comprimidos para que um pico de
  1000 nits chegue ao branco.
- As engines num mesmo contexto ou dispositivo compartilham essa conversão, e ela vai embora com a última. Libere todas
  as engines e deixe a limpeza delas rodar (no executor do OpenGL ou em `VKContext.retire`) antes de destruir o contexto
  ou o dispositivo.
- As engines de software recebem BGRA que o _FFmpeg_ converte com a matriz e o range declarados, sem tone mapping de
  HDR.

O OpenAL precisa do seu contexto atual em toda thread do player, incluindo o ticker de sincronização. O Java Sound não
precisa de lock extra, e quando um bloco de áudio não cabe na linha, ele abre uma maior e descarta o que a antiga ainda
tinha.

> [!IMPORTANT]
> **OpenAL:** áudio de 4, 6, 7 e 8 canais precisa de `AL_EXT_MCFORMATS` numa engine comum (as engines espaciais juntam
> tudo em estéreo), amostras float e double mono e estéreo precisam de `AL_EXT_FLOAT32` e `AL_EXT_DOUBLE` (o float
> surround vem com `AL_EXT_MCFORMATS`), e um relógio que leve em conta a latência de saída do dispositivo precisa de
> `AL_SOFT_source_latency`; sem elas, o áudio é convertido para o que o dispositivo toca. Os
> [processadores de ambiente](#processadores-de-ambiente) que usam EFX precisam de `ALC_EXT_EFX`.

O app standalone (abrindo o JAR do WATERMeDIA) usa Vulkan, a menos que você escolha OpenGL, e quando o Vulkan não está
disponível ele abre em OpenGL daquela vez sem mudar a sua escolha. `-Dwatermedia.engine=opengl` ou
`-Dwatermedia.engine=vulkan` força a engine em uma execução. As configurações dele (engine, escala da interface, efeito
CRT e som de clique) ficam salvas em `config/app.properties`.

### Decodificação com Vulkan
Por padrão, `VKContext.deviceInfo()` retorna null e o vídeo é enviado da RAM. Sobrescreva-o com o jeito como você criou
o seu dispositivo (a cadeia de features passada para `vkCreateDevice`, que você não pode liberar nem mudar enquanto o
dispositivo existir, as extensões de instância e de dispositivo ativadas e as filas criadas por família) e o _FFmpeg_
decodifica H.264, H.265 e AV1 com Vulkan Video, sem passar pela RAM.

> [!IMPORTANT]
> A decodificação com Vulkan precisa de:
> - Uma instância e um dispositivo Vulkan 1.3 com `timelineSemaphore` e `synchronization2` ativados.
> - `VK_KHR_video_queue`, `VK_KHR_video_decode_queue` e a extensão de decodificação de cada codec a acelerar:
>   `VK_KHR_video_decode_h264`, `VK_KHR_video_decode_h265` ou `VK_KHR_video_decode_av1`.
> - Filas sobrando no seu dispositivo, ou as extensões de memória e semáforo externos para um gêmeo, ambos descritos
>   abaixo.
> - Nativos com Vulkan Video (`CodecsAPI.vulkanDecode()` retorna true) e `codecs.ffmpeg.hardwareAccel` ativado.

Então o _FFmpeg_ decodifica em um de dois lugares:

- **O seu dispositivo**, quando ele tem filas sobrando para o _FFmpeg_: uma de compute (que também aceita
  transferências) diferente de `queue()` e uma de decodificação de vídeo, com `queue()` criada por último em
  `queueFamily()`. O _FFmpeg_ fica com todas as outras filas de cada família e faz submits nelas a partir das suas
  threads, então enquanto existirem players não toque nelas nem chame `vkDeviceWaitIdle`; espere na sua fila
  (`vkQueueWaitIdle` sob o `queueLock()`).
- **Um gêmeo**, quando o seu dispositivo não tem essas filas, mas ativa `VK_KHR_external_memory_win32` e
  `VK_KHR_external_semaphore_win32` no Windows, ou `VK_KHR_external_memory_fd` e `VK_KHR_external_semaphore_fd` nos
  outros sistemas. A engine cria um segundo dispositivo na mesma GPU, o _FFmpeg_ decodifica lá e cada imagem é importada
  para o seu dispositivo. As suas filas continuam só suas.

Em qualquer um dos casos, libere todos os players antes de destruir o dispositivo ou a instância dele.

> [!IMPORTANT]
> Vídeos 4:2:2, 4:4:4 e de 12 bits só decodificam na GPU pela _libplacebo_, que transforma todo layout decodificado em
> RGBA SDR (com tone mapping do HDR). Ela precisa de `hostQueryReset`, `runtimeDescriptorArray`,
> `shaderStorageImageArrayNonUniformIndexing` e `maintenance4` no dispositivo de decodificação e, no seu próprio
> dispositivo, de uma segunda fila em `queueFamily()`; um gêmeo ativa essas features sozinho quando a GPU as tem. Sem a
> _libplacebo_, só streams 4:2:0 (de 8 e 10 bits) decodificam na GPU, e a engine os converte com os seus próprios
> shaders.

## 3.4 ÁUDIO ESPACIAL
Crie a engine com `PlayerAPI.alEngine(true)` antes de montar o player; o modo espacial fica fixo por toda a vida dela. O
áudio estéreo e surround é juntado em estéreo (mono continua mono) e toca por sinks, que são fontes mono posicionais. O
`alEngine()` comum toca tudo numa única fonte sem posição, e o Java Sound não tem áudio espacial (ele retorna `false`).

A engine começa com um sink primário em `Mix.MONO`, sem posição. Passe um `SpatialAudio` para posicioná-lo no mundo, ou
`null` para voltar à reprodução simples, sem posição nem efeitos. Volume, mudo, velocidade, pausa e `sync` chegam a
todos os sinks.

```java
import org.watermedia.api.player.SFXEngine.SpatialAudio;

final ALEngine audio = PlayerAPI.alEngine(true);
final SpatialAudio position = new SpatialAudio(
        blockX + 0.5, blockY + 0.5, blockZ + 0.5,
        8.0f, 64.0f, 1.0f, false, null);
audio.spatialAudio(position);
```

Crie, atualize e libere a engine no executor de som do host, com o contexto OpenAL dele atual. O dispositivo, o contexto
e o listener são seus, e precisam durar mais que os players que os usam.

- O `FFMediaPlayer` usa as suas próprias threads, então o contexto precisa estar atual para o processo inteiro. Hosts
  que o deixam atual só por thread (thread-local) não são suportados.
- A engine rejeita um contexto diferente ou ausente, e nunca troca nem recria o seu.
- Libere os players antes de recarregar um dispositivo e depois crie engines novas no novo contexto.
- `FFMediaPlayer.release()` interrompe o pipeline dele e espera ele terminar antes de apagar a fonte: chame antes de
  destruir o contexto, nunca de um callback desse pipeline.

O `SpatialAudio` rejeita posições que não cabem num float do OpenAL, qualquer coisa fora de
`0 < referenceDistance < maxDistance` e um rolloff negativo (0 desliga a atenuação). Como ele atenua depende do modelo
de distância do seu host; a API nunca mexe nele, no listener nem na velocidade da fonte, então `maxDistance` nem sempre
significa silêncio.

### Sinks: pares estéreo e alto-falantes extras
Uma única decodificação alimenta todos os sinks, então um par estéreo ou um alto-falante extra não custa um segundo
download nem uma segunda decodificação. Cada sink toca um `ALEngine.Mix`: `LEFT`, `RIGHT` ou `MONO` (a média). Em mídia
mono todas as mixagens soam iguais, então um par estéreo nunca fica mudo.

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

- O sink primário é dono de `player.audioSource()`, controla o relógio e vive tanto quanto a engine (o `release()` dele
  retorna `false`). `player.sinks()` lista o primário primeiro; sem uma engine OpenAL espacial, `sinks()` devolve uma
  lista vazia e `addSink(...)` devolve `null`.
- Todos os sinks enfileiram as mesmas amostras e são controlados juntos, então um par estéreo fica alinhado amostra por
  amostra. Adicionar um sink durante a reprodução, ou trocar uma mixagem em mídia estéreo, realinha as filas com o
  primário, com uma pausa mínima.
- Cada sink tem o seu próprio `spatialAudio(...)`: o adaptador de ambiente recebe a fonte daquele sink, e
  `sink.release()` faz o reset dele antes de apagar a fonte. Liberar o player libera todos os sinks.
- Adicione, altere e libere sinks no executor de som com o contexto atual; as consultas deles (`source()`, `mix()`,
  `spatialAudio()`, `released()`) não precisam dele.
- Um host pode usar a fonte de um sink no seu sistema de som e mudar o ganho, o pitch e a posição dela, mas nunca tocar,
  enfileirar, desenfileirar ou apagar essa fonte. Um sink novo começa com o ganho e o pitch da engine.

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
- Antes de cada `process`, a posição é restaurada e os filtros e envios da fonte são limpos, então você pode mover
  `AL_POSITION`, mas precisa aplicar o ambiente completo em toda chamada.
- Limite a frequência das atualizações no host (não retornando antes da hora dentro do processador) e distribua muitos
  players entre os ticks.
- A engine apaga só a sua fonte e os seus buffers, nunca os filtros ou os slots de efeito do processador.
- Se `process` ou `reset` lançar exceção, os efeitos são limpos e a exceção segue adiante; um `reset` que falha não
  impede que a fonte seja apagada na liberação.
- `auxOnly = true` pede uma saída só refletida, mas não silencia o caminho direto: deixe o player no mudo quando
  precisar de silêncio total.
- O processador só roda nas suas atualizações, nunca a partir da decodificação. O posicionamento básico não precisa de
  EFX; um processador que usa EFX precisa de um dispositivo que o tenha.

### Verificação
O `SpatialAudioTest` e o `ALSinkTest` testam o áudio espacial e os sinks contra o OpenAL real: argumentos, atenuação,
ambientes, exceções, contextos, mixagens e underruns. Eles precisam de um dispositivo de saída OpenAL, e os casos de
decodificação também precisam dos nativos do _FFmpeg_.

## 3.5 REPRODUÇÃO SINCRONIZADA
`PlayerAPI.serverPlayer()` monta um `ServerMediaPlayer`, um relógio sem mídia nem engines que roda nos dois lados. Ele
acompanha o tempo (início, pausa, seek, velocidade, repetição e fim) e toda mudança incrementa `revision()`. O resto é
com você: quem conduz o relógio, como os snapshots chegam aos clientes e onde você salva a posição.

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
- Corrige com um `seekQuick` (de frequência limitada) quando `drift()` passa de `tolerance(ms)` (um segundo por padrão).

O último snapshot recebido sempre vence, então envie-os em ordem. `authority()` retorna esse snapshot, `authorityTime()`
estima onde o relógio está agora e `following()` diz se o player está seguindo um. A correção nunca mexe na velocidade,
é pulada enquanto carrega ou faz buffering, e em mídia que se repete pega o caminho mais curto ao redor do loop.

Um controle num player que segue o relógio é desfeito no próximo tick, então envie os controles do usuário para o
relógio pelos seus pacotes e deixe o snapshot trazer o resultado. Avançar frame a frame é recusado, e volume, mudo,
escala e áudio espacial sempre ficam locais.

O relógio segura a posição (zero depois de `start()`) até `syncDuration(ms)` ou `live(true)` dizer o que está tocando.
Envie a duração uma vez a partir de um cliente que abriu a fonte (o primeiro valor positivo vence), e restaure uma
posição salva com `syncTime(ms)` depois de `start()`, que começa do zero. Sem duração, ou ao vivo, não há seek
(`canSeek()` é false). `release()` congela a posição e deixa o relógio em `STOPPED`: envie esse último snapshot antes de
descartá-lo, senão os clientes ficam com o anterior. Libere cada player quando a sessão dele terminar.

### Formato do snapshot
`MediaPlayer.PlayerState` é um record big-endian fixo de 27 bytes (versão, revisão, status, tempo, duração, velocidade,
flags). `PlayerState.read(ByteBuffer)` lê só esses bytes, seja qual for a ordem do buffer, e deixa o resto para o seu
transporte; quando ele rejeita um snapshot, a posição do buffer não se mexe. Confira você mesmo quem enviou cada
snapshot: a biblioteca não identifica ninguém.
