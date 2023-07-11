Kotlin code of Spine SDK follows the [standard conventions](https://kotlinlang.org/docs/coding-conventions.html) with the extensions and modifications described below.

## Property names for dependency objects

Instead of [Gradle version catalogs](https://docs.gradle.org/current/userguide/platforms.html#sub:version-catalog) we declare dependencies as Kotlin objects. 

> See the `io.spine.internal.dependency` package  under `buildSrc` of a Spine SDK subproject for details.

Kotlin [conventions for property names](https://kotlinlang.org/docs/coding-conventions.html#property-names) encourage using [`SCREAMING_SNAKE_CASE`](https://en.wikipedia.org/wiki/Snake_case) for constant properties. Properties like version number of Maven coordinates of a dependency objects are `String` constants. Unlike in Kotlin conventions, we use `lowercaseCamelCase` for naming such properties for better readability of a Gradle build file.
