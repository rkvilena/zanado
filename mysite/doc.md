Zanado is an offline file-transfer app for moving files between an Android phone
and a Windows PC over the local network. The device holding the file becomes a
one-shot HTTP server; the other scans a QR code, streams the file directly, and
commits it to Downloads only after a SHA-256 check passes. One Flutter codebase
ships both platforms, with all transfer state flowing through Riverpod
controllers over a platform-agnostic domain layer.

## The problem
Moving a file between phone and PC usually means a cloud round-trip (data cost,
someone else's server) or a cable (friction). The interesting constraint is not
the UI — it is making a transfer trustworthy over a flaky LAN: a killed app, a
dropped Wi-Fi signal, or a stalled connection must never leave a corrupt or
phantom file behind.

## Shape of the system
- Sender (`TransferServer`) — hashes the chosen file, opens a one-shot
  token-gated `dart:io` HTTP server, and shows a `zanado://` QR payload.
- Receiver (`TransferReceiver`) — connects, streams bytes to a `.part` file,
  verifies size + SHA-256, then commits to `Downloads/zanado`.
- `domain/` — pure models and the `StorageRepository` interface; no I/O, no UI.
- `data/` — network plus platform storage: `LocalStorageRepository` (Windows)
  and `MediaStorageRepository` (Android, via a Kotlin MediaStore channel).
- `features/` — screens and Riverpod controllers that own all async state; the
  screens themselves are stateless views.
- Flow: pick → hash → serve + QR → scan/connect → stream to `.part` → verify →
  commit.

## Key decisions
- One Flutter/Dart codebase for both targets, sharing the wire protocol so the
  two sides cannot drift — at the cost of a per-platform MethodChannel and
  platform-composed layouts.
- `dart:io` HTTP behind a short-lived random token, no cloud relay — offline by
  construction, but the whole protocol (auth, expiry, cleanup) is owned here.
- Receiver-side SHA-256 is the authoritative success signal, and bytes stay in
  `.part` until verified — a failed transfer leaves nothing behind, and the
  sender never claims the receiver succeeded.
- Platform storage sits behind one `StorageRepository` interface chosen at
  startup, keeping controllers and tests platform-agnostic — new storage
  behavior must be implemented twice.

## Boundaries
- Plain HTTP over the LAN: token-gated but unencrypted — trusted networks only.
- One file per session, no resume: an interrupted transfer restarts from zero.
- The storage screen lists only files Zanado received, not a general file browser.

## Stack
Flutter / Dart · dart:io HTTP · Riverpod · Android MediaStore (Kotlin MethodChannel)

## Going deeper
- Architecture: https://github.com/rkvilena/zanado/blob/main/docs/architecture.md
- Decisions (ADRs): https://github.com/rkvilena/zanado/blob/main/docs/architectural-decisions.md
