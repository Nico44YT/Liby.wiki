The wiki is written for the newest version of Liby which is at time of writing this v2.0


## How to Add Liby to Your Project

**Step 1: Add the CurseMaven Repository**
To download Liby from CurseMaven, you first need to add the repository to your ```build.gradle``` file:
```gradle
repositories {
    maven {
        url "https://cursemaven.com"
    }
}
```
**Step 2: Add the Liby Dependency**
1. Find the Correct Maven Snippet:
- Go to the [CurseForge project page](https://www.curseforge.com/minecraft/mc-mods/liby) for Liby.
- Navigate to the Files section and find the version compatible with your Minecraft setup.
- Expand the Curse Maven Snippet for the version you need.
- Copy the provided Maven snippet.

2. Add the Dependency:
- After copying the snippet, add it to the dependencies block in your build.gradle. Here’s an example:
```gradle
dependencies {
    // Add the Liby dependency using the Maven snippet
    modImplementation "curse.maven:liby-1115157:<file-id>"

    // (I'm gonna be honest, idk if this breaks stuff if you jar-in-jar include Liby but try it out and see if it works)
    include "curse.maven:liby-1115157:<file-id>"

    // Liby dependency
    implementation "org.reflections:reflections:0.10.2"
}

```


