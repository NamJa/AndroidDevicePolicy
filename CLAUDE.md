# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Android Device Policy app (`com.placen.androiddevicepolicy`) — a single-module Kotlin Android app using Jetpack Compose and Material Design 3. Targets Android 9+ (minSdk 28), compileSdk 36.

## Build Commands

```bash
# Build
./gradlew build
./gradlew :app:assembleDebug

# Unit tests
./gradlew :app:testDebugUnitTest

# Single test class
./gradlew :app:testDebugUnitTest --tests "com.placen.androiddevicepolicy.ExampleUnitTest"

# Instrumented tests (requires connected device/emulator)
./gradlew :app:connectedDebugAndroidTest

# Lint
./gradlew :app:lint

# Clean
./gradlew clean
```

## Architecture

- **Single Activity**: `MainActivity` (ComponentActivity) with Compose `setContent`
- **UI**: Jetpack Compose with Material 3, edge-to-edge rendering, dynamic color on API 31+
- **Theme system**: `ui/theme/` package — `Color.kt`, `Theme.kt` (light/dark/dynamic), `Type.kt`
- **Build**: Gradle with Kotlin DSL, version catalog (`gradle/libs.versions.toml`), AGP 9.1.0, Kotlin 2.2.10
- **Java target**: 11
- **Gradle JVM toolchain**: 21 (auto-resolved via foojay)

## Key Paths

- `app/src/main/java/com/placen/androiddevicepolicy/` — main source
- `app/src/test/` — JUnit 4 unit tests
- `app/src/androidTest/` — Espresso instrumented tests
- `gradle/libs.versions.toml` — centralized dependency versions
