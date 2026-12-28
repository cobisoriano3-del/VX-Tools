# Initial Setup Decisions

Last reviewed: 2026-12-29

## Confirmed

| Item | Decision |
|---|---|
| App name | VX Tools |
| Repository | cobisoriano3-del/VX-Tools |
| Visibility | Public |
| Language | Kotlin |
| UI toolkit | Jetpack Compose |
| Design system | Material 3 |
| Architecture direction | MVI-style state and events |
| Local metadata | Room |
| Preferences | DataStore |
| Async | Coroutines and Flow |
| Navigation | Navigation 3 |
| File selection | Storage Access Framework |
| Shizuku | Official API; diagnostics-first |
| Target Android | Android 16 / API 36 |
| Initial Gradle layout | One app module |

## Proposed, not finalized

| Item | Proposal | Follow-up |
|---|---|---|
| Minimum SDK | API 26 | Confirm device support and dependency requirements. |
| Compile SDK | API 36 | Confirm SDK installation in Android Studio. |
| Android Gradle Plugin | To be selected | Verify compatibility with the chosen Kotlin and Compose compiler plugins. |
| Gradle wrapper | To be selected | Match the selected AGP requirements. |
| JDK | To be selected | Match the selected AGP requirements. |
| Kotlin | Current stable 2.x | Verify exact version and plugin compatibility at implementation time. |
| Compose BOM | Current stable | Verify exact version at implementation time. |
| Navigation 3 | Current stable | Verify exact artifact versions at implementation time. |
| Room | Current stable | Verify exact version at implementation time. |
| DataStore | Current stable | Verify exact version at implementation time. |

## Deferred
- Exact Hilt and KSP versions and plugin wiring
- Exact Shizuku API artifact/version and permission flow
- Application ID and app versioning
- Final minimum SDK
- License selection
- Whether any future game-facing integration is technically and policy-compliant

Do not add Gradle scripts using guessed plugin combinations. Verify official compatibility and select the toolchain as one coherent set before creating the wrapper and version catalog.
