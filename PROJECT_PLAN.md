# Offline Media Vault — Project Execution Plan

## 1. Project purpose

Build a new, standalone Android application that stores **photos and videos only** in an encrypted local vault. The app must work fully offline and must not depend on Filen servers, accounts, cloud sync, or network access.

This repository is independent of all previous Stealth Vault projects.

## 2. Non-negotiable product and security requirements

- Supported media: photos and videos only.
- Local-first storage; no internet permission or network dependency in the production app unless a future, explicitly approved requirement changes this.
- A forgotten/lost vault password means permanent loss of access to the vault contents.
- No recovery key, password reset backdoor, master recovery account, or server-assisted recovery.
- Password changes are allowed only after successful authentication with the current password and must not require decrypting/re-encrypting every media file unnecessarily.
- Use modern, reviewed cryptography and a documented key hierarchy. Candidate design: Argon2id for password-based key derivation; a random vault master key; per-file random data-encryption keys; AES-256-GCM authenticated encryption; authenticated metadata. Final parameters and format must be threat-modelled and tested before implementation.
- Encrypt media incrementally in bounded-size chunks. Do not load entire large videos into memory.
- Use unique nonces/IVs per encryption operation and a carefully specified per-chunk nonce strategy; prevent nonce reuse under the same key.
- Bind file identity, format version, chunk index/count, and relevant metadata using authenticated data or an authenticated manifest.
- Keep filenames, thumbnails, indexes, and other identifying metadata encrypted or generated/stored only in protected app-private storage.
- Never log passwords, keys, plaintext metadata, or media contents.
- Do not delete an original media item until the encrypted copy has been completely written, durably finalized, integrity-checked, and successfully decrypted/verified through the intended read path.
- If encryption, verification, storage, or deletion authorization fails, preserve the original and report the state clearly.
- Handle Android media deletion consent/permissions correctly; do not promise silent deletion where Android requires user approval.
- Handle process death, force-stop, low storage, low memory, device restart, and power loss without corrupting the vault or deleting the only good copy.
- Restoration to the public gallery is an explicit user action and must write a verified plaintext output before reporting success.
- Clearly document platform limits: app-level encryption cannot protect data on a fully compromised/rooted device or from malware running with sufficient privileges; flash storage does not guarantee forensic secure deletion of old blocks.

## 3. Filen research and licensing gate

Study Filen's public source code for design ideas, cryptographic formats, edge-case handling, and tests. Do not copy or adapt source files until the exact license of each relevant repository/component and all obligations have been reviewed.

Research references:
- https://github.com/FilenCloudDienste/filen-rs
- https://github.com/FilenCloudDienste/filen-ts

Initial observations to verify:
- Filen Rust SDK v3 source includes AES-256-GCM and Argon2id password derivation.
- Some Filen data encryption helpers operate on an in-memory Vec; our large-video implementation must instead use a carefully designed streaming/chunked format.
- The TypeScript repository identifies AGPL-3.0. Verify each source repository/component license independently before any reuse.
- Treat Filen as a reference, not as an assumed security certification or a drop-in offline vault engine.

## 4. Architecture decisions to make before implementation

- Minimum Android SDK and target SDK.
- Kotlin/Android architecture and dependency choices.
- Password encoding, normalization, length policy, and Argon2id parameters based on measured target-device memory/latency.
- Master-key wrapping and key hierarchy; avoid making Android Keystore or biometrics an undocumented recovery path.
- On-disk container format, authenticated manifest, chunk size, nonce derivation, and crash-safe commit protocol.
- Metadata database schema and encrypted thumbnail cache.
- Import/export state machine and Android MediaStore deletion/consent behavior.
- Backup exclusion, screenshot/recents policy, clipboard policy, temporary-file policy, and lifecycle lock behavior.
- Signing and GitHub Actions release workflow.

No cryptographic format should be treated as final until it has tests, documented invariants, and review.

## 5. Execution stages and status

Status vocabulary:
- NOT STARTED
- IN PROGRESS
- BLOCKED
- COMPLETE (only with evidence/review)

### Stage 0 — Requirements and repository setup
Status: COMPLETE (repository setup evidence: main + `work/project-foundation`; plan and README committed; no app code merged)
- [x] Confirm standalone new repository.
- [x] Confirm photos and videos only.
- [x] Confirm fully offline operation.
- [x] Confirm forgotten password means permanent loss of access.
- [x] Confirm original deletion only after successful encrypted-copy verification.
- [x] Establish development branch (`work/project-foundation`).
- [x] Add this plan to the development branch and keep it updated.

### Stage 1 — Filen source and license research
Status: COMPLETE (source review and license gate recorded; no Filen code copied)
- [x] Inspect Filen Rust v3 crypto source.
- [x] Inspect Filen Rust shared data-crypto helpers.
- [x] Inspect Filen mobile AES-GCM helper.
- [x] Verify repository and SDK crate license: AGPL-3.0 for both checked repositories and `filen-sdk-rs` crate.
- [x] Review Argon2id password derivation, key split, AES-GCM metadata/data handling, known-answer tests, and malformed-input tests.
- [x] Record design lessons and exclude cloud authentication, sync, sharing, and server-dependent features.
- [x] Record that Filen Rust README labels the project actively developed and partially implemented; it is not adopted as a production vault dependency.

### Stage 2 — Threat model and security design
Status: IN PROGRESS (draft in `SECURITY_DESIGN.md`; design review and exact format remain open)
- [x] Define initial assets, attackers, trust boundaries, and out-of-scope threats.
- [x] Draft password KDF and key hierarchy; exact parameters remain unapproved.
- [x] Draft authenticated chunked media format and nonce uniqueness in `FORMAT_SPEC.md`; exact format remains subject to review and test vectors.
- [x] Draft encrypted metadata and thumbnail handling.
- [x] Draft crash-safe writes, import transaction states, and deletion gate.
- [x] Draft lock, backup, logs, temporary files, playback, and restore behavior in `SECURITY_DESIGN.md`; platform/version details still require final review.
- [ ] Review design before coding.

### Stage 3 — Android project foundation
Status: NOT STARTED
- [ ] Create native Android project structure.
- [ ] Configure build, dependencies, formatting, and static analysis.
- [ ] Configure GitHub Actions debug/release builds.
- [ ] Ensure no network permission/dependency in the app.
- [ ] Add tests and architecture documentation.

### Stage 4 — Cryptographic core
Status: NOT STARTED
- [ ] Implement and test password KDF.
- [ ] Implement master-key and per-file key management.
- [ ] Implement authenticated chunk encryption/decryption.
- [ ] Implement encrypted metadata and authenticated manifests.
- [ ] Test wrong password, tampering, truncation, reordering, and corruption.
- [ ] Review key erasure limits and secret lifetime in memory.

### Stage 5 — Media import, storage, and restore engine
Status: NOT STARTED
- [ ] Implement photo/video selection and import.
- [ ] Implement bounded-memory chunk streaming.
- [ ] Implement crash-safe temporary-to-final encrypted writes.
- [ ] Verify encrypted output using the real read/decrypt path.
- [ ] Delete originals only after verification and required Android authorization.
- [ ] Implement resumable/recoverable operation states after process death.
- [ ] Implement verified restore/export.

### Stage 6 — Gallery and playback UI
Status: NOT STARTED
- [ ] Implement password setup and unlock.
- [ ] Implement photo grid and image viewer/zoom.
- [ ] Implement video grid, duration display, and playback.
- [ ] Implement selection, bulk actions, and sorting.
- [ ] Implement explicit restore and delete-from-vault flows.

### Stage 7 — Defense-in-depth hardening
Status: NOT STARTED
- [ ] Exclude vault data from Android cloud/device backups as designed.
- [ ] Protect recents/screenshots and app-switcher previews.
- [ ] Protect temporary files, thumbnails, caches, and logs.
- [ ] Review clipboard, share intents, and external viewer exposure.
- [ ] Review lock-on-background and process lifecycle behavior.
- [ ] Review permissions and privacy disclosures.

### Stage 8 — Verification and security review
Status: NOT STARTED
- [ ] Unit, integration, and property-based crypto tests.
- [ ] Import/export tests for large videos and large libraries.
- [ ] Test interruption, force-stop, reboot, low storage, and low memory.
- [ ] Test corrupted/truncated/reordered chunks and metadata.
- [ ] Test wrong password and permanent lockout behavior.
- [ ] Test original preservation when any import/verification/deletion step fails.
- [ ] Perform code review and dependency/license audit.
- [ ] Record evidence and unresolved risks.

### Stage 9 — Release
Status: NOT STARTED
- [ ] Configure stable release signing and update compatibility.
- [ ] Produce and verify release APK.
- [ ] Test clean install and in-place update.
- [ ] Publish release notes and user-facing security limitations.

## 6. Workflow and change-control rules

- Work on a development branch, not directly on main, after repository bootstrap.
- Keep main as the stable baseline. No merge to main without explicit user approval.
- Follow the stages in order; a bug or subtask must not erase or silently reorder remaining work.
- Do not mark a stage complete without test evidence or explicit review.
- Before each stage, state its goal, scope, risks, and acceptance criteria.
- After each stage, report changed files, test/build evidence, known limitations, and remaining tasks.
- Prefer careful verification over speed. Do not make speculative claims that a feature works.
- Keep code comments and technical documentation in English.
- Update this file whenever a decision, status, or acceptance result changes.

## 7. Current repository baseline

- Repository: https://github.com/ahmedbadrnote-code/Offline-Media-Vault
- Initial default branch: main
- Repository was empty at project start.
- First commit is intended to contain project planning only; implementation work must proceed on a separate development branch.
