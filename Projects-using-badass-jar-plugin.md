# Projects using badass-jar-plugin

This page is to list projects using badass-jar-plugin and implementation notes about how it was used in each project.


## [Supernaut.FX](https://github.com/SupernautApp/SupernautFX)

Use of `badass-jar-plugin` is currently in a draft PR, see https://github.com/SupernautApp/SupernautFX/pull/29

Supernaut.FX release builds are made with JDK 17 and the project has been oriented towards recent JDKs from the beginning. There is a base module (`app.supernaut`) that previously required JDK 9, but with the `badass-jar-plugin` I was able to make it support JDK 8 while retaining the `module-info` allowing it to be used with `jlink`. The other modules require JavaFX and JDK 11, so do not use the `badass-jar-plugin`.

So the right approach for this project was to put `module-info.java` in `src/main/java` and have the default JDK be JDK 11.

See the [build.gradle](https://github.com/SupernautApp/SupernautFX/blob/c5060964b4ba3661ad0f12a09f6063c7067f944c/modules/app.supernaut/build.gradle) for the `app.supernaut` base module. (currently using `badass-jar-plugin` 2.0.0-rc3)