**Table of contents**

 * [Dokka in multi-project](#dokka-in-multi-module-projects)

**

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
where `configureForKotlin()` is the extension from `buildSrc/DokkaExts.kt`.
```

### Configuring root project task
```kotlin
val dokkaHtmlMultiModule by tasks.getting(DokkaMultiModuleTask::class) {
    configureStyle()
}
``` 
where `configureStyle()` is the extension from `buildSrc/DokkaExts.kt`.
