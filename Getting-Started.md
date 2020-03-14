To add Citadel to your development workspace, add the following to your build.gradle:

```java
repositories{   
     maven {     
          name = "CurseForge"
          url = "https://minecraft.curseforge.com/api/maven/" 
     }
}
```

above

```java
apply plugin: 'net.minecraftforge.gradle'
```

Below, add 
```java
compile 'citadel:citadel:VERSION_NUMBER-MC_VERSION:deobf'
```

(where VERSION_NUMBER is a version of citadel, ex. 1.0.0, and MC_VERSION would be the minecraft version, ex. 1.15.2) inside the `dependencies` block. Your build.gradle should look similar to the following...

```java
...

buildscript {

    ...

}

repositories{

	maven {

            name = "CurseForge"

            url = "https://minecraft.curseforge.com/api/maven/"

    }

}

apply plugin: 'net.minecraftforge.gradle'


...

dependencies {

    minecraft 'net.minecraftforge:forge:MC_VERSION-FORGE_VERSION'

    compile 'citadel:citadel:1.1.0-1.15.2:deobf'

}


...

```