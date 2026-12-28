# VX Tools

VX Tools is an Android project for organizing and previewing user-provided Mobile Legends: Bang Bang (MLBB)-related visual assets.

**Status:** repository setup and planning only. No APK has been built, signed, or released.

## Planned first-version features
- Hero skin asset library
- Recall, elimination, spawn, and skill-effect collections
- Local asset import, organization, search, favorites, and file information
- Backup and restore for VX Tools-managed data
- Shizuku connection and permission diagnostics
- Android and game-version compatibility information

## Technology direction
- Kotlin, Jetpack Compose, and Material 3
- One Android application module initially
- MVI-style UI state and events
- Room for local asset metadata
- Preferences DataStore for app settings
- Kotlin Coroutines and Flow
- Navigation 3
- Android Storage Access Framework for user-selected files
- Official Shizuku API for supported diagnostics and explicitly authorized operations

See docs/PROJECT_PLAN.md, docs/COMPATIBILITY.md, and docs/SETUP_DECISIONS.md.

## Scope and safety
- The initial app is a local asset library and manager. It does not promise to inject or apply assets inside MLBB.
- Shizuku does not automatically grant access to another app's private data.
- Anti-cheat bypasses, game-integrity circumvention, gameplay manipulation, and competitive-advantage features are out of scope.
- Users must have the rights to import and use their assets. The project will not redistribute copyrighted MLBB assets without authorization.
- No game files will be modified automatically. Any future operation affecting game data requires separate review and explicit user confirmation.
- No ban-free or universal-compatibility claims are made.

## Repository status
- [x] Public repository created
- [x] Initial setup documentation
- [ ] Confirm minimum Android version
- [ ] Finalize and add Gradle project configuration
- [ ] Implement the local asset-library foundation
- [ ] Add tests and perform a diagnostic review
- [ ] Build or release an APK (requires separate approval)

No license has been selected. Until one is added, normal copyright restrictions apply.
