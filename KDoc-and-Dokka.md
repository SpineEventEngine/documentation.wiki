This page describes only documentation aspects of programming in Kotlin. For general conventions please see [Kotlin code style](https://github.com/SpineEventEngine/documentation/wiki/Kotlin-code-style).
***

**Table of contents**

 * [Dokka in multi-project](#dokka-in-multi-module-projects)
 * [KDoc guidelines](#kdoc-guidelines)

***

## Dokka in multi-module projects

Dokka [works differently](https://kotlinlang.org/docs/dokka-get-started.html) in single- and multi-module projects. 
Things to remember for multi-module project:
 1. Apply the Dokka plugin to the root project and subprojects.
 2. The task which creates the documentation for submodules has the type `DokkaTaskPartial`.
 3. The task which gathers HTML documentation in the root of multi-module project has the type `DokkaMultiModuleTask`.

### Configuring tasks in modules

```kotlin
tasks.withType<DokkaTaskPartial>().configureEach {
    configureForKotlin()
}
```
where `configureForKotlin()` is the extension from `buildSrc/DokkaExts.kt`.

### Configuring root project task

```kotlin
val dokkaHtmlMultiModule by tasks.getting(DokkaMultiModuleTask::class) {
    configureStyle()
}
```

where `configureStyle()` is the extension from `buildSrc/DokkaExts.kt`.

## KDoc guidelines
Please use these [guidelines for Android developers](https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/docs/kdoc_guidelines.md) as general rules. Recommendations and requirements specific to Spine SDK are described below.

### Layout of descriptions
Unlike in Java, we cannot put the description of a parameter on the next line below its name. Such a layout is not understood by IDEA. We have to do it like this:
```kotlin
/**
 * ...
 *
 * @param language The language served by this action.
 * @property subject The Protobuf declaration served by this action.
 */
```

