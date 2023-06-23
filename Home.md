# Installation
_Docs are forge only, but also supports fabric_

**CurseMaven**
You can easy install WATERMeDIA using CurseMaven repository.
First, set-up your maven in your repositories

```gradle
repositories {
    // jcenter()
    // mavenCentral()
    // maven { url "https://repo.spongepowered.org/maven" }
    // maven { url "https://maven.tterrag.com/" }
    // maven { url 'https://jitpack.io' }
    maven {
        url "https://www.cursemaven.com"
        content { includeGroup "curse.maven" }
    }
}
```


Then you have to set WATERMeDIA version
check out the latest version here: https://www.curseforge.com/minecraft/mc-mods/watermedia/files
```gradle
dependencies {
    minecraft 'net.minecraftforge:forge:1.18.2-40.2.7'
    annotationProcessor 'org.spongepowered:mixin:0.8.5:processor'

    implementation fg.deobf("curse.maven:watermedia-869524:${watermediaversion}")
}

```