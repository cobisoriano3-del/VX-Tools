# VX Tools — Project Plan

## Product goal
Build a dark-themed Android app for cataloging, previewing, and managing visual assets supplied by the user. The first dependable deliverable is a local library; direct in-game application is not assumed or promised.

## First-version scope

### Asset library
- Browse hero skins, recall effects, elimination effects, spawn effects, and skill effects.
- Import files through Android's Storage Access Framework (SAF).
- Store metadata such as display name, category, source URI, file size, and favorite state.
- Search, filter, favorite, and inspect imported items.
- Handle empty states, unsupported files, revoked permissions, and provider errors.

### Asset management
- Store structured metadata locally.
- Retain access only to files and folders explicitly selected by the user.
- Explain when a source file is missing or no longer accessible.
- Back up and restore VX Tools metadata and user-selected content only when explicitly chosen.

### Shizuku
- Report whether Shizuku is installed, running, and authorized.
- Explain permission state and provide diagnostics.
- Do not treat Shizuku authorization as proof that MLBB private files are accessible.
- No anti-cheat bypass or hidden game modification.

### Compatibility
- Display Android version and app capability checks.
- Treat MLBB-version compatibility as unknown until tested and documented.
- Never label an untested operation compatible.

## Architecture
Start with one Android application module. Organize packages by responsibility; do not introduce multiple Gradle modules prematurely.

Suggested packages under com.vxtools:
- app
- navigation
- core/model
- core/database
- core/storage
- core/shizuku
- data
- domain
- feature/home
- feature/library
- feature/assetdetails
- feature/import
- feature/backup
- feature/diagnostics

Use MVI-style UiState, UiEvent, and one-shot UiEffect where appropriate. Keep composables state-hoisted and keep file/database work outside composition.

## Technology direction
- Kotlin and Jetpack Compose
- Material 3 dark theme
- Coroutines and Flow
- Room for local metadata
- Preferences DataStore
- Navigation 3
- Hilt only after current compatibility is checked and dependency wiring is needed
- SAF for user-controlled file selection
- Official Shizuku API behind an isolated integration boundary

## Milestones

### Milestone 0 — repository setup
- [x] Project overview and scope boundaries
- [x] Project plan and compatibility notes
- [x] Android/Gradle .gitignore
- [ ] Confirm minimum SDK and exact dependency set
- [ ] Add Gradle wrapper and Android project configuration

### Milestone 1 — local library foundation
- [ ] App entry point and navigation shell
- [ ] Dark Material 3 theme
- [ ] Local database and asset metadata model
- [ ] Import one user-selected file through SAF
- [ ] Display imported assets and handle missing permissions

### Milestone 2 — organization
- [ ] Categories and filters
- [ ] Search and favorites
- [ ] Asset details and file information
- [ ] Safe metadata backup and restore

### Milestone 3 — Shizuku diagnostics
- [ ] Detect service and authorization state
- [ ] Explain permission and compatibility limitations
- [ ] Add only operations explicitly supported by Android and Shizuku

### Milestone 4 — quality review
- [ ] Unit tests for state transitions and repositories
- [ ] UI tests for core library flows
- [ ] Accessibility and permission-path review
- [ ] Finish implementation, diagnose, fix findings, and re-check

APK compilation, signing, and release are separate actions requiring explicit approval.

## Out of scope
- Anti-cheat or game-integrity bypasses
- Gameplay automation or manipulation
- Silent or automatic modification of MLBB files
- Redistribution of copyrighted assets without permission
- Ban-free or universal-compatibility promises
