# 5. 编解码器

> [!WARNING]
> 实验性功能：`decode`、`reader`、`sniff` 和 `encoder`
> 可能在任何更新中发生变化，所以暂时不要在你的模组中使用它们（见[公开包与内部包](ZH-CN-1-Startup#12-公开包与内部包)）。

> [!NOTE]
> 可配置项：`codecs.maxImageSourceSize`、`codecs.png.failOnCorruptedData`、`codecs.png.useBKGDChunk`、
> `codecs.svg.maxSize` 和 `codecs.vp8.brokenTokens`。请查看 `config/watermedia.toml` 中它们的注释。

`CodecsAPI` 提供解码器（`ImageReader`）和编码器（`Encoder`）。图片无论静态还是动态，都使用我们自己的纯 Java
编解码器，既不需要启动，也不需要 _FFmpeg_；视频则交给 _FFmpeg_。

## 5.1 解码器

### 静态图片

PNG、JPEG、WebP、SVG 和 Netpbm。

```java
ImageData image = CodecsAPI.decode(bytes);                   // A byte[], A ByteBuffer OR AN InputStream
ByteBuffer pixels = image.frames()[0];                       // TIGHTLY PACKED; JPEG AND WEBP COME ROTATED TO THEIR EXIF ORIENTATION
PixelFormat format = image.format();                         // BGRA (GRAY FOR GRAYSCALE JPEGS)
int width = image.width();
int height = image.height();

ImageData rgba = CodecsAPI.decode(bytes, PixelFormat.RGBA);  // ASK FOR BGRA, RGBA OR GRAY AND IT CONVERTS
```

### 动态图片

GIF、APNG 和动态 WebP。读取器会逐帧遍历，而不是把所有帧都保存在内存中。

```java
try (ImageReader reader = CodecsAPI.reader(buffer)) {        // DON'T CHANGE buffer UNTIL THE READER CLOSES
    int frames = reader.frameCount();
    boolean forever = reader.repeat() == ImageData.REPEAT_FOREVER;
    reader.addFilter(new DownscaleFilter(0.5f));             // OPTIONAL: SHRINKS EVERY FRAME, NEVER ENLARGES

    while (reader.hasNext()) {
        ByteBuffer frame = reader.next();                    // REUSED ON THE NEXT CALL: COPY IT TO KEEP IT
        long delayMs = reader.delay();                       // HOW LONG THIS FRAME STAYS ON SCREEN
    }
    boolean rewound = reader.reset();                        // BACK TO THE FIRST FRAME; false WHEN IT CAN'T
    ImageData all = reader.readAll();                        // OR EVERY FRAME LEFT AT ONCE, AS COPIES
}
```

### 任意图片

```java
MediaType type = CodecsAPI.sniff(buffer);                    // IMAGE, VIDEO, AUDIO... FROM THE FIRST BYTES
ImageMetadata info = reader.metadata();                      // ON AN OPEN READER: title(), authors()... AND value(CodecsAPI.METAKEY_EXIF)

try {
    ImageData image = CodecsAPI.decode(bytes);
} catch (UnsupportedFormatException unsupported) {
    // A VALID FILE USING A FEATURE THE DECODER LACKS: FALL BACK TO ANOTHER DECODER
} catch (CodecException broken) {
    // A BROKEN OR OVERSIZED FILE
}
```

`sniff` 能识别为图片的某些格式（BMP、TIFF、AVIF……）还没有解码器。对于你自己的引擎，`new BcReader(buffer)` 可以读取 DDS
纹理中压缩的 BC1、BC3 和 BC7 块；内置引擎暂时还不能绘制它们。

### 视频

视频和音频在播放器内部解码：用 `PlayerAPI.player` 创建一个播放器（见[播放媒体](ZH-CN-3-Playing-media#3-播放媒体)）。

## 5.2 编码器

```java
Set<VideoCodec> videoCodecs = Container.MP4.video();         // WHAT EACH CONTAINER ACCEPTS; A TRACK THAT
Set<AudioCodec> audioCodecs = Container.MP4.audio();         // DOESN'T FIT IS REFUSED BEFORE THE FILE IS TOUCHED
```

每个编码器每次调用接收一帧，格式为 `Encoder.Video`
中指定的格式，时间戳以微秒为单位且持续递增；每一帧会一直持续到下一帧。请从单个线程向每个编码器输送数据。

### 静态与动态图片

PNG（收到多于一帧时写成 APNG）和 GIF，无需 _FFmpeg_。它们接受 RGBA、BGRA、RGB 或 GRAY 帧。

```java
// STATIC: ONE FRAME AND NO AUDIO TRACK
Encoder.Video png = new Encoder.Video(VideoCodec.PNG, 512, 512, PixelFormat.RGBA, 1);
try (Encoder encoder = CodecsAPI.encoder(Container.PNG, Path.of("logo.png"), png, null)) {
    encoder.video(pixels, 0);
}

// ANIMATED: MORE FRAMES; THE FULL CONSTRUCTOR ADDS QUALITY (0 TO 100, 50 BY DEFAULT) AND PLAYS (0 LOOPS FOREVER)
Encoder.Video gif = new Encoder.Video(VideoCodec.GIF, 320, 240, PixelFormat.BGRA, 30, 80, 0);
try (Encoder encoder = CodecsAPI.encoder(Container.GIF, Path.of("clip.gif"), gif, null)) {
    for (int i = 0; i < frames.length; i++) encoder.video(frames[i], i * 33_333L);
}
```

### 视频文件

通过 _FFmpeg_ 支持 MP4、MOV、MKV 和 WebM，另外还有仅限音频的 Ogg。它们接受任何原始 `PixelFormat`。

```java
Encoder.Video video = new Encoder.Video(VideoCodec.H264, 1280, 720, PixelFormat.BGRA, 60); // THE FULL CONSTRUCTOR SETS QUALITY, LIKE ON IMAGES
Encoder.Audio audio = new Encoder.Audio(AudioCodec.AAC, 48_000, 2, SampleType.S16);
try (Encoder encoder = CodecsAPI.encoder(Container.MP4, Path.of("clip.mp4"), video, audio)) { // IOException WITHOUT FFMPEG
    encoder.video(frame, ptsUs);                             // EXACTLY video.frameBytes() BYTES
    encoder.audio(pcm);                                      // INTERLEAVED SAMPLES FROM TIME ZERO: PAD A LATE START WITH SILENCE
}                                                            // close() FINISHES THE FILE, WRITTEN AS <file>.part UNTIL THEN
```
