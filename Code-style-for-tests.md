## Prefer Kotlin over Java
Tests in Kotlin are less verbose. 

Use [Kotest](https://kotest.io/) for assertions.

Test suite classes should be named after the pattern `<TestSubject>Spec`. 
Here's an example of the test suite code layout:

```kotlin
@DisplayName("`Conventions` should")
internal class ConventionsSpec {
    //...
}
```
Please note the following details about the above example:
  * `@DisplayName` is used with the back-ticked name of the test subject.
  * The test suite class is declared using `internal` access modifier.

## Naming test suite classes
The source code file for the test suite should be named after the class: `ConventionsSpec.kt`.

### Test suites in Java
If we have a test suite in Kotlin, but also want to test Java-specific API, the test suite class should be named after the pattern: `<TestSubject>JavaSpec`.

  > This way both Kotlin and Java classes come next to each other in alphabetical sorting.

### Naming integration tests

Test suite classes (and hence files) should be named after the following pattern: `<Subject>IgTest`, where `Ig` stands for "**I**nte**g**ration".

## Naming and formatting for nested test classes
For the nested classes prefer backicked names over `@DisplayName` annotations.

When using backticked names please put them on a new line, like this:

```kotlin
    @Nested inner class
    `to obtain custom error message when validating on runtime if` {
       //...
    }
```

This layout makes it easier to see what the `inner class` is about.
