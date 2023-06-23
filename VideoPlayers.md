VideoPlayer is a abstract class, contains all basic methods to control multimedia.
You can make extensions of WATERMeDIA or custom VideoPlayers to be compatible with any other mod.


# VideoLanPlayer
Is the most popular player, uses VLC to work.

**USAGE**
```java
var player = new VideoLanPlayer(null, RenderCallback, BufferFormatCallback);
player.start("https://www.youtube.com/watch?v=YIC1aK6CleE&ab_channel=Hahar666");
```

**EVENT MANAGER**
```java
player.events.setMediaFinishEvent((player, data) -> {
     LOGGER.info("Player was finished")
})
```

