# CLAUDE.md

This file provides guidance for AI assistants working with the Android Developer Roadmap codebase.

## Project Overview

This is a dual-purpose repository:

1. **Educational resource** — A visual roadmap for learning Android development, provided as images, PDFs, and multilingual README files.
2. **Companion Android app** — A simple Jetpack Compose app that renders the roadmap image with zoom/pan support.

The roadmap visuals are designed in **Figma** and exported as PNG images. The Android app simply displays these images.

## Repository Structure

```
android-developer-roadmap/
├── app/                          # Android application module
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── kotlin/io/getstream/androiddeveloperroadmap/
│       │   ├── MainActivity.kt   # Single activity; entry point
│       │   └── ui/theme/         # Compose theme (Color, Shape, Type, Theme)
│       └── res/                  # App resources (icons, values)
├── figma/                        # Figma source design files (.fig)
├── images/                       # Roadmap PNG exports (light + dark variants)
├── pdf/                          # PDF exports of the roadmap
├── .github/
│   ├── workflows/build.yml       # CI: builds on push/PR to master
│   ├── pull_request_template.md
│   └── CODEOWNERS                # @skydoves owns all files
├── build.gradle                  # Root Gradle build (versions, Spotless config)
├── settings.gradle               # Project settings; includes :app module
├── gradle.properties             # JVM args, AndroidX flags, Kotlin style
├── spotless.license.kt           # Apache 2.0 license header template
├── README.md                     # English (primary)
├── README_*.md                   # Translations (AR, BD, CN, DE, ES, FA, FR,
│                                 #   ID, IT, JP, KHM, KR, PT, SWA, TH, TR, VI)
└── CONTRIBUTING.md               # Contribution guide (Figma-based workflow)
```

## Android App Details

- **Application ID**: `io.getstream.androiddeveloperroadmap`
- **Package**: `io.getstream.androiddeveloperroadmap`
- **minSdk**: 23 | **targetSdk**: 34 | **compileSdk**: 34
- **Language**: Kotlin (JVM target 17)
- **UI toolkit**: Jetpack Compose

### Key Dependencies

| Dependency | Version | Purpose |
|---|---|---|
| `androidx.compose.*` | 1.6.1 | UI framework |
| `androidx.activity:activity-compose` | 1.7.2 | Compose integration |
| `com.github.skydoves:landscapist-coil` | 2.3.1 | Image loading |
| `me.saket.telephoto:zoomable-image-coil` | 0.8.0 | Pinch-to-zoom image |

### App Architecture

The app is intentionally minimal — a single screen with a single purpose:

- `MainActivity` sets up Compose content with `AndroidDeveloperRoadmapTheme`
- `AndroidRoadmap()` composable loads and displays the roadmap PNG from a remote URL using `ZoomableAsyncImage`
- The theme supports both light and dark mode via `isSystemInDarkTheme()`

## Build System

Uses **Gradle with Groovy DSL** (not Kotlin DSL).

### Key Version Variables (defined in `build.gradle`)

```groovy
compose_version = '1.6.1'
compose_compiler_version = '1.5.9'
compose_activity_version = '1.7.2'
landscapist_version = '2.3.1'
```

### Common Gradle Commands

```bash
# Build the project (also runs Spotless check)
./gradlew build

# Apply code formatting (run before committing)
./gradlew spotlessApply

# Check formatting without applying
./gradlew spotlessCheck

# Assemble debug APK only
./gradlew assembleDebug
```

## Code Style & Formatting

**Spotless** + **ktlint** enforces formatting on all `*.kt` files.

### Rules

- **Indentation**: 2 spaces (not 4), including continuation indent
- **Trailing whitespace**: trimmed
- **Final newline**: required
- **License header**: every `.kt` file must begin with the Apache 2.0 header from `spotless.license.kt`
- **Kotlin code style**: `official` (set in `gradle.properties`)

### License Header (required on every `.kt` file)

```kotlin
/*
 * Copyright 2021 Stream.IO, Inc. All Rights Reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

Always run `./gradlew spotlessApply` before committing Kotlin code changes.

## CI/CD

GitHub Actions (`.github/workflows/build.yml`) runs on every push and pull request targeting the `master` branch:

1. Checks out the repository
2. Sets up JDK 17 (Zulu distribution)
3. Caches Gradle dependencies and wrapper
4. Runs `./gradlew build`

PRs must pass the CI build before merging.

## Contribution Workflow

### For Roadmap Visual Changes

The roadmap is designed in **Figma**. To modify it:

1. Open the `.fig` file from `/figma/` in Figma
2. Edit nodes by double-clicking; copy-paste existing nodes to add new ones
3. Export the updated `.fig` file to `/figma/Android Developer Roadmap 2022.fig` (via Figma Menu → File → Save local copy)
4. Export the roadmap as PNG to `/images/android_developer_roadmap.png` (select all, right-side Export panel)
5. Also export a dark variant to `/images/android_developer_roadmap_dark.png` if applicable

### For Android App Changes

1. Make code changes in `app/src/main/kotlin/`
2. Run `./gradlew spotlessApply` to apply formatting
3. Run `./gradlew build` to verify the build passes
4. Submit a PR — all PRs require code review

### PR Checklist

- [ ] `./gradlew spotlessApply` run and changes committed
- [ ] `./gradlew build` passes locally
- [ ] PR description explains the change and links related issues
- [ ] PR type identified (bugfix / new feature / breaking change)

## Translations

The roadmap README is available in 17+ languages. Translation files follow the pattern `README_<LANG_CODE>.md`. When updating the English `README.md`, consider whether corresponding translation files need updating, and note that in the PR.

## Key Conventions

1. **No unit tests exist** — this project has no test source sets; `./gradlew build` runs compilation and Spotless checks only.
2. **Single module** — only the `:app` module exists; do not add submodules without discussion.
3. **Groovy DSL** — the project uses `.gradle` (Groovy), not `.gradle.kts` (Kotlin DSL). Keep new build script additions in Groovy.
4. **Internet permission** — the app requires `android.permission.INTERNET` because the roadmap image is loaded from a remote URL.
5. **Minimal app** — the app's purpose is to display the roadmap image. Avoid adding unnecessary complexity or dependencies.
6. **@skydoves is the sole CODEOWNER** — all PRs require approval from `@skydoves`.
