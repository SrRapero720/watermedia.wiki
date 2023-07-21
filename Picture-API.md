# Getting started
picture API is kinda simple, you fetch, API stores and you uses

## FETCH PICTURES - FIRST STEPS
To fetch a picture you need to make a new instance from the abstract class `PictureFetcher`
```java
String url = "https://pbs.twimg.com/media/F1dzet5aEAIwt5_?format=jpg&name=large"
PictureFetcher fetcher = new PictureFetcher(url) {

  // RenderablePicture can be a gif or a image, depends on what URL contains
  public void onSuccess(RenderablePicture picture) {
    // here you can handle the successfull picture response
  }

  public void onFailed(Exception e) {
    // here you can handle the fatal error on the picture response
  }

};

```