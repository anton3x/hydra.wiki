# Change default folder for new Wine prefixes 

This Wiki page describes one of the three issue that our group analyzed and fixed for Hydra - in this case, a feature request to allow users to change the default folder where new Wine prefixes are created.

## Issue

https://github.com/hydralauncher/hydra/issues/2223

## Overview

This change adds a setting that allows users to change the default base folder Hydra uses when creating new Wine prefixes on Linux.

Previously, Hydra always created default-managed Wine prefixes inside its built-in config path. With this change, users can choose a different folder from the Compatibility settings page while keeping Hydra's existing behavior of creating one Wine prefix per game.

The work described in this page corresponds to pull request:

https://github.com/hydralauncher/hydra/pull/2224

## Requirements

The original issue is short, but the requested behavior is clear: users want to be able to choose a different default folder for newly created Wine prefixes.

- Hydra should keep creating one Wine prefix per game by default
- users should be able to choose the parent folder where those per-game prefixes are created
- the new option should live in the existing Compatibility settings section
- clearing the option should restore Hydra's built-in default behavior
- changing the default should not break already installed games

## Relevant source code files

- `src/renderer/src/pages/settings/settings-context-compatibility.tsx` - Compatibility settings UI
- `src/types/level.types.ts` - user preferences type definition
- `src/main/events/user-preferences/update-user-preferences.ts` - persistence and migration logic
- `src/main/main.ts` - main-process startup state loading
- `src/main/services/wine.ts` - shared Wine prefix resolution logic
- `src/locales/*/translation.json` - locale entries for the new setting label

## Implemented behavior

The new option is available in:

- `Settings > Compatibility`

From there, the user can:

- view the current default Wine prefix base folder
- choose a new folder
- clear the custom value and return to Hydra's built-in default

Instead of always using the built-in path, Hydra now resolves the default prefix as:

`<configured-base-folder>/<gameId>`

If no custom folder is configured, Hydra falls back to its original built-in default path.

## Design of the fix

The fix keeps the existing architecture intact. Hydra already had a shared `Wine` service responsible for resolving default and effective Wine prefix paths, so the feature could be added by extending that service to read a configurable base path.

The setting is stored as a user preference and synchronized into the main process when preferences are loaded or updated. This allows all existing consumers of the `Wine` service to pick up the new base folder without needing separate per-feature logic.

The key design constraint was backward compatibility. Many games do not store an explicit `winePrefixPath`; instead, they rely on Hydra to derive the path from the global default. If the global default changes after a game is already installed, the derived path would also change, causing a mismatch between the installed game and its old prefix.

To prevent that regression, Hydra now pins the previously resolved Wine prefix onto existing installed Windows games before saving the new global default. This keeps existing installations stable while allowing the new setting to affect future default-managed prefixes.

## UI screenshots

<img width="1510" height="1094" alt="image" src="https://github.com/user-attachments/assets/c408f1ce-55e4-4d68-8ff1-cd261f8d0bea" />
<img width="1111" height="370" alt="image" src="https://github.com/user-attachments/assets/cd17fdd1-6a57-4e7c-b904-32e1b669b878" />
## Diagrams

### Settings and resolution flow

```mermaid
graph TD
    A[Settings > Compatibility] --> B[Choose default Wine prefix base folder]
    B --> C[updateUserPreferences]
    C --> D[Persist defaultWinePrefixPath]
    D --> E[Wine.syncUserPreferences]
    E --> F[Wine.getDefaultPrefixPath]
    F --> G[Wine.getDefaultPrefixPathForGame]
    G --> H[configured base folder / gameId]

    I[Launch game / open installer / Winetricks / cloud save] --> J[Wine.getEffectivePrefixPath]
    J --> K{Explicit game prefix?}
    K -- Yes --> L[Use stored game.winePrefixPath]
    K -- No --> G
```

### Existing install protection when changing the default

```mermaid
graph TD
    A[User changes default Wine prefix folder] --> B[updateUserPreferences event]
    B --> C{Linux and value changed?}
    C -- No --> D[Save preference normally]
    C -- Yes --> E[Scan games in library]
    E --> F{Game has explicit winePrefixPath?}
    F -- Yes --> G[Leave unchanged]
    F -- No --> H{Game has installed Windows executable?}
    H -- No --> I[Do not pin]
    H -- Yes --> J[Resolve current default prefix for that game]
    J --> K[Store resolved path into game.winePrefixPath]
    K --> D
    D --> L[Future games use new base folder]
```

## Source code fix

### User preferences

Updated in:

- `src/types/level.types.ts`
- `src/main/events/user-preferences/update-user-preferences.ts`
- `src/main/main.ts`

What changed:

- added `defaultWinePrefixPath` to `UserPreferences`
- persisted the setting through the existing preferences flow
- synchronized the value into the main-process Wine service at startup and on preference updates

### Settings UI

Updated in:

- `src/renderer/src/pages/settings/settings-context-compatibility.tsx`

What changed:

- added a new Compatibility setting for the default Wine prefix folder
- added support for choosing and clearing the folder
- kept the description text on English fallback where untranslated locale entries do not exist

### Wine path resolution

Updated in:

- `src/main/services/wine.ts`

What changed:

- the Wine service now reads a configured default base folder
- default per-game Wine prefixes are resolved from that configured path
- the built-in Hydra path remains the fallback when no custom value is set

### Existing install migration

Updated in:

- `src/main/events/user-preferences/update-user-preferences.ts`

What changed:

- before saving a new default Wine prefix base folder, Hydra scans existing games
- installed Windows games that were still using an implicit default prefix are pinned to their current resolved prefix
- this prevents current installations from silently switching to a different prefix path after the setting changes

## Validation

The feature was validated by checking the following behavior:

- a user can select a custom default Wine prefix base folder from Compatibility settings
- clearing the setting restores Hydra's original built-in default
- newly resolved default-managed prefixes use the selected base path
- already installed Windows games keep using their previous Wine prefix after the global default changes
- type checking succeeds after the implementation changes

This behavior matches the intended scope of the pull request:

- a new setting in `Settings > Compatibility` to choose the default folder for new Wine prefixes
- updated Wine resolution logic so default-managed prefixes are derived from the configured folder
- a compatibility safeguard so existing installed games keep their previous resolved prefix instead of switching to the new location

## Fix submission

The issue is tracked at:

https://github.com/hydralauncher/hydra/issues/2223

The pull request was accepted by the maintainers, although it has not been merged yet.

The implementation was submitted in:

https://github.com/hydralauncher/hydra/pull/2224

In short, the feature adds a user-facing setting, updates the shared Wine resolution logic, and preserves compatibility for existing installs when the global default changes.