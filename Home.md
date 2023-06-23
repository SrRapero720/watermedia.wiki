# Installation
_Docs are forge only, but also supports fabric_

Usage for JitPack.io repositories
Add jitpack.io in your repository list (build.gradle)

```gradle
repositories {
    // ...
    maven { url 'https://jitpack.io' }
    maven {
        url "https://www.cursemaven.com"
        content { includeGroup "curse.maven" }
    }
}
```
Now you can use any WATERMeDIA release or a direct branch
Check [Tags](https://github.com/SrRapero720/watermedia/tags) or all [Branchs](https://github.com/SrRapero720/watermedia/branches)
to choose the right version, this example uses tag `1.2.13`

```gradle
dependencies {
    implementation 'com.github.SrRapero720:watermedia:1.2.13'
}
```

To use latest build with latest changes use instead snapshot build (main branch is the latest/untested version)
```gradle
dependencies {
     implementation 'com.github.SrRapero720:watermedia:main-SNAPSHOT'
}
```