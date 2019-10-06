# What is PixelLib?

  PixelLib is a library mod made to make modding a lot easier and designed with the goal of compatibility. By itself it doesn't add much gameplay-wise, aside for maybe a Block of Charcoal, however it's the things that it adds for other mods that matter. This mod is made in Kotlin and as such requires [Kottle](https://www.curseforge.com/minecraft/mc-mods/kottle) to work, however its main features can be used in both Java and Kotlin code (although Kotlin is recommended in some cases). Unlike most library mods, this one isn't designed for a specific set of mods, nor for a specific genre of mods. It's simply made for whoever wants to make use of it. However, it definitely does have a lot of things made specifically for large scale tech mods. Aside from that, it has many utilities to make modding in Kotlin a bit easier.

# Setting up the workspace

  To get PixelLib into your dev environment, you're first going to need to [get Kottle into it](https://github.com/autaut03/kottle) (you don't have to change the TOML if you aren't using Kotlin for your main mod file) and then, since we don't have a Maven (please, anyone, I really need a Maven!), you're going to need to either:
1. Use [CurseMaven](https://github.com/Wyn-Price/CurseMaven)
2. 1. Grab the JAR off of [CurseForge](https://www.curseforge.com/minecraft/mc-mods/pixel-lib/files)
   2. Deobfuscate it using [BON](https://ci.tterrag.com/job/BON2/)
   3. Add it to a file in your project such as `libs` (that is ignored by GitHub)
   4. Add it as a project dependency by adding ```compile files("libs/pixellib-$mc_version-$lib_version-deobf.jar")``` to your dependencies section in the `build.gradle` file