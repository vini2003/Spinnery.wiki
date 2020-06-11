# Introduction
## A powerful, customizable and extensible interface library.

Spinnery is a modern, powerful, customizable and extensible interface library for Minecraft. Written in Java, it features fully customizable themes and widgets, with events for all sorts of actions - all of which you can use.

**Join our Discord [here](https://discordapp.com/invite/586EfTP)!**

# How do I use it?

Spinnery is hosted on [Bintray](https://bintray.com/spinnery/Spinnery/spinnery), where you can find the latests releases for it.
To use it with Gradle, you must first:

- Add it to your `repositores`:

```gradle
repositories {
	maven {
		name = "Spinnery"
		url "https://dl.bintray.com/spinnery/Spinnery"
	}
}
```

- Add it to your `dependencies`:

```gradle
dependencies {
	modCompile "com.github.vini2003:spinnery:${project.spinnery_version}"
	include "com.github.vini2003:spinnery:${project.spinnery_version}"
}
```

- Add `spinnery_version` to your `gradle.properties`:

```gradle
	spinnery_version = X.X.X+fabric-Y
```

With that done, you may now use Spinnery for whatever you desire!