## CURSEMAVEN
CurseMaven uses CurseForge network to download 
any released version even if it wasn't approved.
This option doesn't include JavaDoc or Sources, 
so all stacktrace doesn't going to match with your decompiled bytecode
checkout what is the latest version file ID here: https://www.curseforge.com/minecraft/mc-mods/watermedia

**SETUP IN YOUR GRADLE**
```gradle
repositories {
    maven {
        url "https://www.cursemaven.com"
        content { includeGroup "curse.maven" }
    }
}

dependencies {
    // doesn't require fg.debof() or any debofuscation tool
    implementation "curse.maven:watermedia-869524:latest-version-file-id"
}
```

## JITPACK.IO
JitPack.io is a third-party tool to build and distribute artifacts
using direct GitHub tags or branches
This option includes JavaDoc and Sources <br>
Check all available versions [here](https://github.com/SrRapero720/watermedia/tags)

**SETUP IN YOUR GRADLE**
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    // doesn't require fg.debof() or any debofuscation tool
    implementation 'com.github.SrRapero720.watermedia:build:<version>'
}
```
