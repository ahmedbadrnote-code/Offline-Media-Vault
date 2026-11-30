# Offline Media Vault — Security and Architecture Design (Draft)

Status: DRAFT FOR REVIEW — no production cryptography has been implemented.

## 1. Scope and security goals

The application stores photos and videos only. Media is encrypted before it enters the vault's permanent storage. No network, cloud account, synchronization service, or remote recovery is part of the design.

Primary goals:
- Confidentiality of media and identifying metadata at rest.
- Detection of wrong passwords, tampering, truncation, and chunk reordering.
- Bounded memory use for large videos.
- Crash-safe import and restore.
- Never delete the only good copy of a source media item.
- Clear, permanent loss of access if the vault password is lost.

Out of scope / limitations:
- A rooted or fully compromised device, malicious OS, or malware with access to the unlocked app can capture plaintext.
- Data visible while the vault is unlocked cannot be guaranteed secret from a hostile operating system.
- Flash storage wear-leveling means deleting an original file does not guarantee forensic erasure of every physical flash block.
- This design does not protect against a user deliberately exporting or screen-recording unlocked content.

## 2. Password and key hierarchy — proposed

1. Generate a cryptographically random 256-bit Vault Master Key (VMK) at vault creation.
2. Generate a unique random 128-bit salt for password derivation.
3. Derive a 256-bit Key-Encryption Key (KEK) from the password using Argon2id (version 0x13). Memory, iteration, and parallelism parameters will be selected using published guidance and measured on supported Android devices; do not copy Filen's parameters blindly.
4. Encrypt/wrap the VMK with AES-256-GCM under the KEK using a fresh random 96-bit nonce. Authenticate the vault format/version and KDF parameters as AAD.
5. On unlock, derive KEK from the entered password and authenticate/decrypt the wrapped VMK. A wrong password fails authentication; there is no fallback or recovery secret.
6. Derive separate metadata and key-wrapping subkeys from the VMK using HKDF-SHA-256 with distinct, fixed context labels.
7. Generate an independent random 256-bit Data Encryption Key (DEK) for every media item. Wrap each DEK with the key-wrapping subkey using AES-256-GCM and a fresh random nonce.
8. Use the per-file DEK for that file's chunk encryption only. Never reuse a DEK for another file.

Password change:
- Require the current password and successfully unwrap the existing VMK.
- Derive a new KEK using a new random salt and re-wrap the same VMK with a new nonce.
- Do not re-encrypt every media item merely to change the password.
- If the current password is unavailable, the vault cannot be reset while preserving data.

Android Keystore:
- Do not make Android Keystore or biometrics a required factor for recovering the VMK. A device reset, app reinstall, or hardware-key invalidation must not silently become a second undocumented recovery dependency.
- Any optional biometric convenience unlock must be designed separately, must not replace the password setup, and must clearly explain device-bound loss behavior. It is not part of the initial security baseline.

## 3. Chunked media container — proposed

Use a versioned binary container with:
- A small, strictly parsed public header containing only non-sensitive format/version information and an opaque random file identifier.
- An encrypted/authenticated manifest containing media type, original filename, MIME type, plaintext length, chunk size/count, per-file nonce prefix, plaintext digest, and wrapped DEK.
- A sequence of independently authenticated AES-256-GCM ciphertext chunks.
- A finalization marker/manifest written only after all chunks are complete.

Nonce strategy:
- Each file gets a fresh random DEK and a fresh random nonce prefix.
- Construct each 96-bit chunk nonce from a per-file random 32-bit prefix plus the monotonically increasing 64-bit chunk index (big-endian).
- Reject chunk index overflow and malformed or duplicate indices.
- Never retry encryption of different plaintext under an already-used (DEK, nonce) pair. If an interrupted temporary file is resumed, either prove the exact chunk plaintext and nonce state or discard the temporary encrypted file and restart with a fresh DEK/prefix.
- The file manifest and chunk AAD bind the format version, opaque file ID, chunk index, and relevant lengths, preventing undetected chunk swapping or reordering.

The exact binary layout, maximum chunk count, chunk size, and AAD encoding must be specified in a format document and covered by test vectors before implementation.

## 4. Metadata and thumbnails

- No plaintext filename, path, date label, location, or descriptive metadata in filenames, logs, or database columns.
- Database rows use opaque random identifiers and minimal operational state only.
- Sensitive metadata is encrypted with a dedicated VMK-derived metadata key and authenticated with record ID + schema version as AAD.
- Thumbnail cache files are encrypted at rest. Decrypted thumbnails should be held in memory only as long as required and cleared from app-owned caches when locking.
- Do not write decrypted media to shared storage for ordinary viewing or playback. Use controlled app-private temporary streams/files only when required by Android APIs, and clean them up on lock/close.

## 5. Import transaction and source deletion gate

Import states (persisted without sensitive plaintext):
1. SELECTED
2. COPYING_TO_ENCRYPTED_TEMP
3. ENCRYPTED_TEMP_FINALIZED
4. AUTHENTICATED_READBACK_VERIFIED
5. SOURCE_DELETE_AUTHORIZED
6. SOURCE_DELETE_CONFIRMED
7. COMMITTED

Rules:
- Stream from the selected ContentResolver URI into an app-private temporary encrypted file using bounded buffers.
- Do not delete or modify the source while encryption is in progress.
- Flush/sync the temporary file; finalize the authenticated manifest.
- Read the encrypted file back through the actual decrypt/verify path, checking every chunk tag, manifest, exact byte count, and plaintext digest.
- Re-check the source identity/availability as far as Android's MediaStore/provider contract permits.
- Atomically promote the verified encrypted temp file into its final vault location and commit its opaque database record BEFORE attempting source deletion. This makes the verified vault copy durable first.
- Only then request deletion authorization for the exact source URI(s).
- On Android 11+ use the MediaStore delete request flow where required. Android documents that createDeleteRequest displays a system consent dialog; Android 12+ offers a special media-management access path that the user may grant. Do not promise silent deletion without the relevant authorization.
- If deletion is denied or fails, keep the verified vault copy and the source, and clearly report that the original was not deleted; do not silently retry or claim hiding succeeded.
- If deletion is confirmed, update the transaction state to SOURCE_DELETE_CONFIRMED/COMMITTED. If the app is interrupted before that update, startup recovery checks the source URI and vault record conservatively; it must never delete a source as an automatic recovery shortcut.
- Startup recovery reconciles temporary files and persisted transaction states without deleting sources automatically.

Safety invariant: at every crash boundary, at least one verified copy must remain. A temporary duplicate is acceptable; losing the only good copy is not.

## 6. Restore/export

- Decrypt into a private temporary output first.
- Verify all chunk tags, manifest, length, and plaintext digest.
- Only after verification, publish/copy to MediaStore or a user-selected destination.
- Do not report success until the destination write is finalized and re-opened/verified as far as the destination provider supports.
- Do not overwrite an existing media item without explicit user action.

## 7. Android platform and storage

- Store vault containers and database in app-internal private storage, not the public DCIM/Pictures/Movies directories.
- Exclude vault content, wrapped keys, and sensitive database data from Android backup/device transfer. Verify the effective backup behavior for supported OS versions and target SDK.
- Use Android's media picker/Photo Picker where appropriate, or MediaStore queries with the narrowest required read permissions. Do not request broad all-files access for this photo/video-only use case.
- Use MediaStore for restore into the public gallery.
- Deletion and write permissions must follow the platform version and user consent model.
- The production app should not request INTERNET permission; dependency and manifest checks must verify this.

## 8. Runtime hardening

- Lock on explicit user action and according to a documented background timeout policy.
- Hide sensitive app-switcher previews and block screenshots where appropriate, while documenting that this is not a complete screen-capture defense.
- Avoid clipboard use for secrets.
- Never log passwords, keys, plaintext metadata, or decrypted content.
- Minimize plaintext lifetime in memory; clear mutable key buffers where feasible, while acknowledging managed-runtime copies and garbage collection limits.
- Use no plaintext cache, crash attachment, analytics, or remote telemetry containing user data.
- Treat biometric unlock as a separate future feature, not a substitute for password-based key recovery.

## 9. Proposed implementation stack

- Native Android application using Kotlin.
- Jetpack Compose for UI, subject to repository scaffold and dependency review.
- AndroidX lifecycle and WorkManager only where they fit the durable import/export state model; do not assume WorkManager alone guarantees uninterrupted work.
- Room or an equivalent local database may store opaque IDs and transaction state only; sensitive metadata remains encrypted.
- A well-maintained cryptographic provider/library with explicit AES-GCM and Argon2id support; dependency provenance, licensing, platform support, and test vectors must be reviewed before selection.
- No custom cryptographic primitives.

## 10. Required design-review questions before implementation

- Supported Android minimum/target SDK and Photo Picker strategy.
- Argon2id parameters calibrated on representative devices without making unlock unusably slow or memory-exhaustive.
- Exact chunk size, file format, nonce/AAD encoding, manifest authentication, and maximum file size.
- Whether source deletion should occur before or after final atomic promotion, based on a crash-state proof.
- Temporary plaintext policy for video playback and thumbnail generation.
- Backup exclusion and app reinstall/device migration behavior.
- Biometric unlock is excluded from the initial baseline unless explicitly added after review.

## 11. Reference material

- Filen Rust v3 crypto: https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/src/crypto/v3.rs
- Filen Rust shared crypto helpers: https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/src/crypto/shared.rs
- Filen Rust SDK crate manifest (AGPL-3.0): https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/Cargo.toml
- Filen Rust repository license (AGPL-3.0): https://github.com/FilenCloudDienste/filen-rs/blob/main/LICENSE
- Filen TypeScript repository license (AGPL-3.0): https://github.com/FilenCloudDienste/filen-ts/blob/main/LICENSE
- Android MediaStore media deletion and management: https://developer.android.com/training/data-storage/shared/media
- Android storage overview: https://developer.android.com/training/data-storage

This is an engineering design draft, not a claim of a completed security audit.
