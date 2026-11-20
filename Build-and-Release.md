# Build and Release

## IntelliJ plugin

Prerequisites: JDK 17+, Git, the Gradle wrapper.

`@bash
GRADLE_USER_HOME=<workspace>/.gradle-home ./gradlew test
GRADLE_USER_HOME=<workspace>/.gradle-home ./gradlew buildPlugin
`@

Signing and publishing use environment variables stored outside the repository:

`@bash
source <signing-dir>/publish-env.sh
GRADLE_USER_HOME=<workspace>/.gradle-home ./gradlew signPlugin verifyPluginSignature
GRADLE_USER_HOME=<workspace>/.gradle-home ./gradlew publishPlugin
`@

Artifacts are written under `build/distributions/`.

Before publishing:

`@bash
python3 scripts/check-release-notes.py
`@

## GitHub release

1. Update `gradle.properties` version.
2. Update `marketplace/change-notes.html`.
3. Run tests and the privacy scan.
4. Build and sign.
5. Commit and push.
6. Create a tag and GitHub release.
7. Upload the signed ZIP.

## VS Code extension

`@bash
cd git-commit-helper-vscode
npm test
npm run package
`@

The VSIX is written under `dist/`. Installing it for a local check:

`@bash
code --install-extension dist/commit-helper-0.1.0.vsix
`@

VS Code Marketplace publishing requires a Personal Access Token and a registered publisher. Do not store the token in the repository.

## Versioning

- Patch releases for prompt/rendering fixes.
- Minor releases for user-visible features such as smart split.
- Keep the IntelliJ and VS Code package versions independent.

