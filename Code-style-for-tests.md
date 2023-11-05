## Prefer Kotlin over Java
Tests in Kotlin are less verbose. 

Use [Kotest](https://kotest.io/) for assertions.

Test suite classes should be named after the pattern `<TestSubject>Spec`. 
Here's an example of the test suite code layout:

```kotlin
@DisplayName("`Conventions` should")
inner class ConventionsSpec {
    //...
}
```
Please note the following details about the above example:
  * `@DisplayName` is used with the backticked name of the test subject.
  * The test suite class is declared using `inner` access modifier.

The source code file for the test suite should be named after the class: `ConventionsSpec.kt`.

## Test suites in Java
If we have a test suite in Kotlin, but also want to test Java-specific API, the test suite class should be named after the pattern: `<TestSubject>JavaSpec`.

  > This way both Kotlin and Java classes come next to each other in alphabetical sorting.
