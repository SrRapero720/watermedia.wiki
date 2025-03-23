# Summary
All classes you need to look at are placed in the package `org.watermedia.api`, API classes have static methods with enough Java docs to know how methods works

# Pictures
To request a new picture, you must need to get the cache version of the picture. Archieve that using `image.ImageAPI#getCache(URI, Executor)`
- `URI`: URI its the representation of the MRL, you can easily create a URI using `new URI(String)`.
- `Executor`: Its the Render Thread executor for async rendering operationns, internally watermedia creates the texture ID and uploads the buffers, not requiring any special action. In minecraft context, the Executor its the `Minecraft` instance itself (which extends executor)

To load the picture, you must do the next steps
1. Declare the usage using `ImageCache#use()`
2. Check the status using `ImageCache#getStatus()`: must be waiting to load the image
3. Load the picture using `ImageCache#load()`
4. Stay checking the status until it was `READY` or `FAILED`
  - If status is `READY` you can get the `image.ImageRenderer` using `ImageCache#getRenderer()` NOTE: If the result `ImageCache#isVideo()`, result will still be `READY`, and by default the renderer will be the "Failed to Load VLC" picture, you can handle isVideo to create a new media player, 
  - If status is `FAILED` you can get the Exception causing it using `ImageCache#getException()`

# Video
You can create a VideoPlayer using `new player.videolan.VideoPlayer(MediaPlayerFactory, Executor)`
To start the playback, use `VideoPlayer#start(URI)`
