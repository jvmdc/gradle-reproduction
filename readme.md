# gradle-wrapper: checksum and build file not updated without `gradleWrapper`

Minimal reproduction for [renovatebot/renovate discussion #49012](https://github.com/renovatebot/renovate/discussions/49012).

## Setup

- `gradle/wrapper/gradle-wrapper.properties` points at Gradle 8.10.2 and sets `distributionSha256Sum`.
- `build.gradle` configures the `wrapper` task with the same `gradleVersion` and `distributionSha256Sum`.
- `renovate.json` only enables the `gradle-wrapper` manager.
- `.github/workflows/gradle.yml` runs `./gradlew --version` on every PR, which downloads the distribution and verifies `distributionSha256Sum`.
- Renovate runs self-hosted with the default `allowedUnsafeExecutions`, so `gradleWrapper` isn't allowed.

## Current behaviour

The Gradle Wrapper update PR only changes `distributionUrl` in `gradle/wrapper/gradle-wrapper.properties`.

- `distributionSha256Sum` keeps the 8.10.2 checksum, so `./gradlew` on the PR branch fails with `Verification of Gradle distribution failed!`.
- `build.gradle` keeps `gradleVersion = '8.10.2'` and the old checksum. Without the checksum line, the PR builds and can be merged, and the next `./gradlew wrapper` writes 8.10.2 back into `gradle-wrapper.properties`.

## Expected behaviour

Neither step runs Gradle, so both happen without `gradleWrapper`:

- `distributionSha256Sum` in `gradle-wrapper.properties` is updated to the checksum of the new distribution.
- `gradleVersion` and `distributionSha256Sum` in `build.gradle` are updated to match.

`gradle-wrapper.jar`, `gradlew` and `gradlew.bat` aren't regenerated, because that needs `./gradlew :wrapper`.

## How to reproduce

Run self-hosted Renovate against this repository without setting `allowedUnsafeExecutions`, for example:

```sh
RENOVATE_TOKEN=<token> pnpm dlx renovate --platform=github jvmdc/gradle-reproduction
```

Then look at the Gradle Wrapper update PR.
