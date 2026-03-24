# Share game link to a friend (#1994)

## Overview

This change adds a way to share a game repack through Hydra's existing deep link protocol.

The generated link uses the `hydralauncher://` scheme and points to the game details page, while also carrying enough information to identify the shared repack and its source.

Example:

`hydralauncher://game?shop=steam&objectId=3590&repackId=n00mN8Jn&sourceUrl=https%3A%2F%2Fhydralinks.cloud%2Fsources%2Ffitgirl.json`

The link contains:

- `shop`: game provider/store identifier
- `objectId`: game identifier inside the selected shop
- `repackId`: the shared repack identifier
- `sourceUrl`: the source JSON URL used to fetch that repack

The goal is to let one user share a specific repack with another user while keeping the implementation aligned with Hydra's current architecture.

## Implemented behavior

### Sender flow

When the user opens a game that already has a recorded download, Hydra can generate a share link from the installed download information.

- The share action is available in the game details hero actions
- Hydra resolves the repack used for the current download by matching `game.download.uri` against `repack.uris`
- Hydra resolves the source URL through the repack's `downloadSourceId`
- Hydra copies a `hydralauncher://game?...` link to the clipboard

### Recipient flow

When the recipient opens the deep link:

1. Hydra launches or focuses the existing window
2. The main process parses the deep link
3. Hydra navigates to the existing game details route: `/game/:shop/:objectId`
4. The forwarded query string keeps `repackId` and `sourceUrl`
5. The game details page opens the repacks modal when `repackId` is present

### If the repack exists locally

- The repacks modal finds the repack by `repackId`
- The matching repack shows a `Shared by friend` badge

### If the repack does not exist locally

- The game details page still opens normally
- The repacks modal shows a warning message
- The modal displays an `Add download source` action
- That action opens Hydra's existing add-source flow with the shared `sourceUrl`

This means the current implementation does not automatically redirect the user to Settings when the source is missing. Instead, it keeps the user in the repacks flow and offers the missing-source action from there.

## Deep link format

Hydra generates links using this format:

`hydralauncher://game?shop=<shop>&objectId=<objectId>&repackId=<repackId>&sourceUrl=<encodedSourceUrl>`

Notes:

- `shop` and `objectId` are required to open the correct game page
- `repackId` is used to identify the shared repack in the repacks list
- `sourceUrl` is URL-encoded and used as a fallback when the recipient does not have the required source configured

## Code changes

### Share link generation

Implemented in:

- `src/renderer/src/pages/game-details/hero/hero-panel-actions.tsx`

What it does:

- resolves the downloaded repack from `game.download.uri`
- resolves the source via `getDownloadSourceById(downloadSourceId)`
- generates the deep link
- copies the link to the clipboard
- shows a success toast

### Game details context

Updated in:

- `src/renderer/src/context/game-details/game-details.context.tsx`
- `src/renderer/src/context/game-details/game-details.context.types.ts`

What changed:

- local download sources are loaded into the game details context
- the context now exposes `getDownloadSourceById(downloadSourceId)`

### Main-process deep link handling

Updated in:

- `src/main/index.ts`

What changed:

- `hydralauncher://game?...` is now supported
- the deep link parser reads:
  - `shop`
  - `objectId`
  - `repackId`
  - `sourceUrl`
- only the expected values are forwarded to the renderer route
- the app redirects to `game/${shop}/${objectId}` with the allowed query params

### Repacks modal behavior

Updated in:

- `src/renderer/src/pages/game-details/game-details.tsx`
- `src/renderer/src/pages/game-details/game-details-content.tsx`
- `src/renderer/src/pages/game-details/modals/repacks-modal.tsx`
- `src/renderer/src/pages/game-details/modals/repacks-modal.scss`

What changed:

- `repackId` and `sourceUrl` are read from the page query string
- the repacks modal opens automatically when a shared repack is present in the URL
- the matching repack displays a `Shared by friend` badge
- when the repack is not available locally, the modal shows a warning banner and an `Add download source` CTA

### Reused existing add-source flow

The implementation reuses Hydra's existing source onboarding flow instead of introducing a new one.

Relevant files:

- `src/main/index.ts`
- `src/renderer/src/context/settings/settings.context.tsx`
- `src/renderer/src/pages/settings/settings-download-sources.tsx`
- `src/renderer/src/pages/settings/add-download-source-modal.tsx`

The CTA opens:

- `hydralauncher://install-source?urls=<encodedSourceUrl>`

That existing flow:

- redirects to Settings
- opens the download-source add modal
- pre-fills the source URL field

## Resolution logic

### Shared link generation

Hydra builds the shared link from the installed download data:

1. read `game.download.uri`
2. match that URI against the available `repacks`
3. get the repack's `downloadSourceId`
4. resolve the source URL from local `downloadSources`
5. generate the deep link and copy it

### Shared repack detection

On the recipient side:

1. `shop` and `objectId` open the game details page
2. `repackId` is used to match the shared repack in the repacks modal
3. if the repack exists locally, Hydra marks it as shared
4. if it does not exist locally and `sourceUrl` is available, Hydra offers the add-source action

## Current limitations

The current implementation intentionally keeps the behavior minimal and aligned with existing flows.

- Hydra does not automatically add missing sources
- Hydra does not automatically return to the game page after the user adds a source
- Hydra does not auto-start a download from the shared link
- Hydra highlights the shared repack only when that repack is already available locally

These choices keep the flow predictable and reuse the current application behavior.

## Diagram

<img width="1028" height="1266" alt="image" src="https://github.com/user-attachments/assets/9e7804cf-f611-40ac-bfd1-4b365b2e7a2f" />

## Benefits

- allows users to share a specific repack, not only a game page
- reuses Hydra's existing `hydralauncher://` protocol
- reuses the existing add-download-source flow
- keeps the deep-link parser strict by forwarding only supported query params
- improves discoverability of the correct repack for the recipient

## Summary

This fix introduces a deep-link-based repack sharing flow built on Hydra's current architecture. A sender can copy a link for the repack used in a game download, and the recipient can open that link directly in Hydra. If the shared repack is available locally, Hydra marks it in the repacks modal. If the required source is missing, Hydra shows a clear add-source call to action using the existing source installation flow.
