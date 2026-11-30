# Filen Source Review — Findings and Reuse Decision

Review date: 2026-11-30

## Repositories reviewed

- https://github.com/FilenCloudDienste/filen-rs
- https://github.com/FilenCloudDienste/filen-ts

## License findings

- The root LICENSE file in filen-rs contains GNU Affero General Public License version 3 (AGPL-3.0).
- The filen-sdk-rs/Cargo.toml package manifest explicitly declares license = "AGPL-3.0".
- The root LICENSE file in filen-ts contains GNU Affero General Public License version 3 (AGPL-3.0).
- This project will not copy or adapt Filen source files or link its SDK as a dependency. We will use the repositories as technical reading material only unless a future explicit licensing decision is made after reviewing all obligations.
- This is an engineering record, not legal advice. Any future code reuse requires a fresh license and dependency audit.

## Relevant implementation observations

### Rust SDK v3

File reviewed:
https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/src/crypto/v3.rs

Observed:
- AES-256-GCM is used for file data and metadata.
- The nonce size is 12 bytes and the authentication tag size is 16 bytes (shared crypto module).
- Argon2id version 0x13 is used for password derivation.
- The source defines parameters m=65536 KiB, t=3, p=4, output length 64 bytes.
- The 64-byte derivation is split into two 32-byte values: one used as an encryption key and one returned as derived-password material.
- Metadata is encrypted with a fresh random nonce and an authentication tag.

Important design difference:
- These are Filen's cloud-account compatibility choices. We will not blindly copy their password derivation output split or parameters. Our vault will use its own documented key hierarchy and parameters calibrated for Android.

### Shared data encryption

File reviewed:
https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/src/crypto/shared.rs

Observed:
- Shared helper encrypts/decrypts a mutable Vec in place.
- It prepends a 12-byte nonce and appends an authentication tag.
- The helper's current interface requires the full payload in memory.

Decision:
- Do not use this helper for large media. The vault requires a separate authenticated chunk format with bounded memory, per-chunk AAD, strict chunk indexing, and an authenticated manifest.

### Mobile AES-GCM helper

File reviewed:
https://github.com/FilenCloudDienste/filen-ts/blob/main/packages/filen-mobile/src/lib/aesGcm.ts

Observed:
- AES-256-GCM uses a 12-byte IV and 16-byte tag.
- Its documented layout is optional prefix byte + IV + ciphertext + tag.
- The source comment says this helper uses no AAD.

Decision:
- We will not copy this file or adopt its serialized format. Our container authenticates header identity and chunk index/length as AAD.

### Tests and defensive parsing

Files reviewed:
- https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/src/crypto/known_answer_tests.rs
- https://github.com/FilenCloudDienste/filen-rs/blob/main/filen-sdk-rs/src/crypto/edge_case_tests.rs

Observed:
- Known-answer tests pin key derivation, cipher, and RSA encodings so dependency changes do not silently alter compatibility.
- Edge-case tests cover malformed input and error-return behavior rather than panics.
- v3 parsing includes explicit length/version/hex validation paths.

Decision:
- Adopt the testing principle: deterministic known-answer vectors plus malformed-input and corruption tests. Do not reuse the source test vectors as proof that our independent implementation is correct; create our own format-specific vectors.

## Project maturity caveat

The filen-rs README says the workspace is actively developed and likely to undergo refactors before a more public release. It also describes filen-sdk-rs as a partial implementation missing some features from the TypeScript SDK.

Therefore:
- Filen is a useful reference, not a production dependency for this offline vault.
- Its stated end-to-end/zero-knowledge model is not treated as an independent security audit or certification.
- Cloud authentication, remote APIs, sharing, sync, and server-oriented cache behavior are outside this project's scope.

## Conclusion

Use the cryptographic design lessons (Argon2id, AES-GCM, independent key domains, explicit versioning, strict parsing, and known-answer tests) while implementing a new offline-specific design. Do not import Filen code into this repository.
