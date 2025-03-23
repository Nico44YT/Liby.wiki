The wiki is written for the newest version of Liby which is at time of writing this v2.0


## How to Add Liby to Your Project

**Step 1: Add the ModrinthMaven Repository**
To download Liby from ModrinthMaven, you first need to add the repository to your ```build.gradle``` file:
```gradle
repositories {
    maven {
        name = "Modrinth Maven"
        url = "https://api.modrinth.com/maven"
    }
}
```
**Step 2: Add the Liby Dependency**
1. Find the Version:
- Go to the [Modrinth project page](https://modrinth.com/mod/liby) for Liby.
- Navigate to the Version section and find the version compatible with your Minecraft setup.
- Copy the version number.

2. Add the Dependency:

```gradle
    modImplementation "maven.modrinth:liby:<version>"
```

- After this the snippet, add it to the dependencies block in your build.gradle. Here’s an example:
```gradle
dependencies {
    // Add the Liby dependency using the Maven snippet
    modImplementation "maven.modrinth:liby:1.21.1-build-2.1.1"

    // (I'm gonna be honest, idk if this breaks stuff if you jar-in-jar include Liby but try it out and see if it works)
    include "maven.modrinth:liby:1.21.1-build-2.1.1"

    // Liby dependency
    implementation "org.reflections:reflections:0.10.2"
}

```


