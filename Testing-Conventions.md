## Naming conventions

Unit tests are named using the `Spec` suffix. They should read as specifications of their subjects. For example:
 * `MethodPatternSpec`
 * `PipelineSpec`.

Integration test classes should have the `IgTest` suffix, where `Ig` stands for "Integration". For example, if a tests runs code generation for rejection types, it should be named as `RejectionCodegenIgTest`.

## Preferred languages and frameworks

Kotlin is the preferred language for new tests because it provides more concise syntax (e.g. via backticked names).

[Kotest](https://kotest.io/) is the preferred assertions framework for the tests. Infix assertion functions provided by Kotest make the code much more readable.
