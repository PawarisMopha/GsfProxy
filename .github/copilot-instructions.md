<!--
SPDX-FileCopyrightText: 2026 PawarisMopha
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Copilot instructions

## Project overview

GsfProxy is a small Android Java application (about 63 tracked paths; roughly 0.9 MB) that provides a compatibility proxy for legacy C2DM/GCM clients. It forwards registration and unregistration intents to GmsCore and is not standalone. The only Gradle module is `services-framework-proxy`; its manifest exposes the proxy service and its Java implementation is `org.microg.gms.gcm.PushRegisterProxy`. Keep changes narrowly scoped and preserve this forwarding behavior and manifest permissions/actions.

## Build and validation

- Use JDK 17 to run Gradle. The Android Gradle Plugin is 8.0.1 and the wrapper pins Gradle 8.1.1 (`gradle/wrapper/gradle-wrapper.properties`). Java source/target compatibility is 8; that does **not** mean the build can run on JDK 8. The first wrapper run downloads Gradle and build dependencies, so network access is needed; no separate Gradle installation or dependency-install step is required.
- From the repository root, run `./gradlew --no-daemon build`. This is the canonical CI command. `.github/workflows/build.yml` runs it on pushes and pull requests with JDK 17 and full Git history. Full history matters because `build.gradle` computes version code/name from Git history and tags.
- The repository has no test source tree or dedicated test workflow. There is no separate lint command in CI; use the full `build` task as the required validation rather than assuming a standalone test/lint run covers it.
- `.github/workflows/build-apk.yml` additionally runs `./gradlew assembleDebug`, but currently selects JDK 8. Recent runs fail during Gradle configuration because AGP 8.0.1 is incompatible with Java 8. Do not treat that workflow as a passing validation; use JDK 17 for any local APK build attempt. The normal JDK-17 `Build` workflow has succeeded.
- `.github/workflows/reuse.yml` runs REUSE compliance on pushes and pull requests. Recent runs fail because multiple pre-existing files lack copyright/license metadata. Add SPDX copyright and license identifiers to new files; docs use `CC-BY-SA-4.0`, while code uses `Apache-2.0`. Expect the repository-wide REUSE job to remain red until its existing omissions are addressed.

## Layout and conventions

- Root `build.gradle` configures AGP, shared SDK/version settings, and Maven repositories; `settings.gradle` includes only `:services-framework-proxy`. `gradlew`/`gradlew.bat` and `gradle/wrapper/` are the pinned build entry point.
- `services-framework-proxy/build.gradle` configures the Android app. Android SDK values are compile 30, target 24, minimum 9; build tools 30.0.3. The manifest is at `services-framework-proxy/src/main/AndroidManifest.xml`; Java is under `services-framework-proxy/src/main/java/`; labels and launcher icons are under `src/main/res/`.
- `README.md` describes the proxy and licensing. There is no `CONTRIBUTING.md`. `.reuse/dep5` assigns `CC-BY-SA-4.0` to launcher PNGs. `user.gradle` and `local.properties` are optional, ignored machine-specific configuration; do not add them to commits.
- `.github/workflows/*.md` are GitHub Agentic Workflow source files and `*.lock.yml` are generated artifacts, not app code. Avoid editing generated lock files unless the task specifically concerns those workflows.

Trust these repository-specific build facts and commands; search the repo only if a detail here is incomplete or has become inaccurate.