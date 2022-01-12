# Publishing

The CI server is configured to publish new artifacts from the `master` branch after a Pull Request is merged. 

The version of the artifacts is taken from the `version.gradle.kts` located in the root directory of a sub-project.

The artefacts built basing on feature branches **must not** be published.
