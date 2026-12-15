# Android Frontend Specification

## 1. Technology Stack

- Platform: Android Native
- Language: Kotlin
- UI Framework: Jetpack Compose
- Design System: Material 3
- Build System: Gradle (Kotlin DSL)
- IDE: Android Studio + VS Code
- Development Environment: Docker Dev Container
- Test Device: Windows Host Android Emulator

## 2. Development Rules

- Use Kotlin and Jetpack Compose for all Android frontend development.
- Follow Material 3 design guidelines.
- Build reusable and modular UI components.
- Separate UI, state management, and data access logic.
- Follow Android development best practices.
- Follow confirmed requirements in `../docs/`.
- Do not independently modify confirmed system requirements or API specifications.
- Do not introduce additional frameworks or dependencies without justification.

## 3. Build & Test

Execute commands from the `app/` directory.

| Task               | Command                          |
| ------------------ | -------------------------------- |
| Debug Build        | `./gradlew assembleDebug`        |
| Unit Tests         | `./gradlew test`                 |
| Instrumented Tests | `./gradlew connectedAndroidTest` |

Instrumented tests require a connected Android Emulator or device.

## 4. Environment Constraints

- Android Studio and Android Emulator run on Windows Host.
- Claude Code and source code development run inside Docker Dev Container.
- Android SDK and JDK must be available inside the Container.
- Do not assume Windows Host ADB is accessible from the Container.
- Use Gradle Wrapper (`./gradlew`) for all Gradle operations.

## 5. Scope

- Own directory: `app/`
- Read-only references: `docs/`
- Do not modify `back-end/` or shared system specifications unless explicitly authorized.
