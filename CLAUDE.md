# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PageKeeper is an Android app (package: `agalfioni.pagekeeper`). Single-module Gradle project using Kotlin and Jetpack Compose with Material 3. Currently at scaffold stage — one Activity, default theme.

## Build Commands

```bash
./gradlew assembleDebug          # Build debug APK
./gradlew assembleRelease        # Build release APK
./gradlew test                   # Unit tests (JVM)
./gradlew connectedAndroidTest   # Instrumented tests (requires device/emulator)
./gradlew test --tests "agalfioni.pagekeeper.ExampleUnitTest"  # Single test class
```

## Architecture

- **UI layer**: Jetpack Compose with Material 3, edge-to-edge enabled
- **Theme**: `PageKeeperTheme` in `app/src/main/java/agalfioni/pagekeeper/ui/theme/` — supports dynamic color (Android 12+) with light/dark fallback schemes
- **Entry point**: `MainActivity` using `ComponentActivity` + `setContent`
- **Min SDK**: 26 (Android 8.0), **Target/Compile SDK**: 36
- **JVM target**: 11
- **Dependency versions**: managed via Gradle version catalog at `gradle/libs.versions.toml`
