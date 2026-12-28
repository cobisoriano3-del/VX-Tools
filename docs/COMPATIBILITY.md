# Compatibility and Platform Notes

## Android target
- Target platform: Android 16 (API level 36).
- Proposed compile SDK: API 36.
- Minimum SDK: undecided. API 26 is only a provisional planning candidate.
- Test on the target Android 16 device and at least one lower supported Android version before claiming compatibility.

## Storage access
Android scoped storage restricts broad access to other apps' private directories. VX Tools should use the Storage Access Framework for files and folders the user explicitly selects.

A persisted URI permission is not a universal filesystem permission. Handle revoked permissions, moved or deleted files, unsupported formats, and provider errors.

## Shizuku
Shizuku can expose certain privileged operations through its supported service model when configured and authorized by the user. It does not automatically:
- root the device;
- grant access to every protected directory;
- bypass Android security boundaries;
- grant access to MLBB private app data; or
- make an operation safe or permitted by the game.

The first Shizuku milestone is diagnostics only. Any future file operation requires a separate feasibility and safety review.

## MLBB compatibility
MLBB resource layouts, file formats, package behavior, and updates can change. Direct resource replacement or in-game visual application is not supported or promised unless independently tested on the relevant game version and device configuration.

Use these evidence labels:
- **Known:** directly verified on a recorded device and version.
- **Unknown:** not yet tested.
- **Unsupported:** known not to work under documented conditions.

Do not display a generic compatible status without evidence.

## Asset rights and safety
Users must have the rights to use assets they import. Do not host or redistribute copyrighted game assets without authorization. Local preview of a user-imported file is distinct from modifying the game.

Anti-cheat bypass, integrity circumvention, gameplay manipulation, and ban evasion are out of scope.
