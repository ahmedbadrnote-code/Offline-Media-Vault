# Offline Media Vault — Encrypted Media Container v1 (Proposal)

Status: PROPOSED SPECIFICATION — requires review and test vectors before implementation. Changing this format after release may require a migration mechanism.

## 1. Design properties

- One container per photo or video.
- Bounded-memory sequential encryption and decryption.
- Independent random DEK per container.
- AES-256-GCM authentication for every chunk and the encrypted manifest.
- Detect chunk modification, truncation, reordering, wrong file identity, and wrong key.
- No plaintext filename, MIME type, duration, or size in the public header.
- No compression is required for v1.

## 2. Vault key schedule

At vault creation:
- vault_id: 16 random bytes.
- password_salt: 16 random bytes.
- VMK: 32 random bytes from the platform CSPRNG.

Password unlock:
- Argon2id v1.3 derives a 32-byte KEK from the UTF-8 password and password_salt.
- Initial benchmark candidate: memory 65,536 KiB, iterations 3, parallelism 1. These are provisional and must be benchmarked on supported devices; store the exact parameters in the vault header so they can be upgraded.
- Wrap the VMK using AES-256-GCM with a fresh random 12-byte nonce. AAD binds vault format version and vault_id.
- Store only salt, KDF parameters, nonce, and wrapped VMK. Never store the password or raw KEK.

Derive independent vault subkeys:
- K_META = HKDF-SHA-256(VMK, salt=vault_id, info="OfflineMediaVault/v1/metadata", L=32)
- K_WRAP = HKDF-SHA-256(VMK, salt=vault_id, info="OfflineMediaVault/v1/file-key-wrap", L=32)

For each media container:
- Generate a new random 32-byte DEK.
- Wrap DEK with K_WRAP using AES-256-GCM and a fresh random 12-byte nonce.
- Never reuse a DEK for another media item.

## 3. Container layout

All integer fields are unsigned big-endian. Parsers must reject unknown mandatory versions, impossible lengths, integer overflow, and trailing/overlapping sections.

### 3.1 Fixed public header — 36 bytes

| Offset | Size | Field |
|---:|---:|---|
| 0 | 8 | Magic bytes: ASCII OMVLT001 |
| 8 | 2 | Container format version: 1 |
| 10 | 2 | Header length: 36 |
| 12 | 16 | Random opaque file_id |
| 28 | 4 | Chunk size: 1,048,576 bytes (1 MiB) |
| 32 | 4 | Random nonce_prefix |

The public header contains no original filename, MIME type, date, duration, location, or plaintext file size. The complete 36 header bytes are authenticated as part of every chunk's AAD and the manifest's AAD.

### 3.2 Encrypted chunk sequence

- Split plaintext into sequential chunks of at most 1 MiB. Empty media files are rejected.
- For chunk index i starting at zero, form the 96-bit nonce as nonce_prefix[4] || uint64_be(i).
- Encrypt each chunk with AES-256-GCM under the file's DEK.
- Chunk AAD is header_bytes[36] || uint64_be(i) || uint32_be(plaintext_chunk_length).
- Store each chunk as ciphertext || 16-byte GCM tag.
- All chunks except the last contain exactly 1 MiB plaintext. The last chunk length is obtained from the authenticated manifest.
- Reject duplicate, missing, reordered, or out-of-range chunk indices. Reject counts that overflow the 64-bit index.
- A partial/incomplete encrypted temporary container is never considered committed.

Nonce safety:
- A new random DEK and nonce prefix are generated for every new import attempt.
- If a temporary import is abandoned and restarted, discard its partial encrypted output and generate a new DEK and prefix. Never encrypt different plaintext using a previously used DEK/nonce pair.
- Retries must not re-encrypt a chunk under a nonce already used by that DEK unless the exact plaintext and state are proven identical; the simpler v1 rule is to restart with a fresh DEK.

### 3.3 Encrypted manifest and footer

The manifest is encrypted using K_META with AES-256-GCM and a fresh random 12-byte nonce. Manifest AAD is the exact 36-byte public header plus ASCII context OMVLT-MANIFEST-v1.

Manifest plaintext is a strict, versioned binary record containing:
- Manifest version.
- Plaintext byte length.
- Chunk count.
- Original filename (UTF-8, length-prefixed, bounded).
- MIME type (bounded).
- Media kind (photo or video).
- Optional duration in milliseconds for video.
- Optional source timestamp, if retained.
- SHA-256 digest of the complete plaintext stream.
- DEK-wrapping nonce (12 bytes).
- Wrapped DEK (32-byte encrypted DEK + 16-byte GCM tag).

The manifest does not contain GPS/location fields in v1. EXIF metadata remains inside the encrypted original media bytes.

Append to the container:
1. 12-byte manifest nonce.
2. Manifest ciphertext plus 16-byte GCM tag.
3. 8-byte unsigned big-endian manifest ciphertext length (not including nonce).
4. 8-byte footer magic: ASCII OMVEND01.

To parse:
- Read the final 16 bytes and validate footer magic.
- Read manifest ciphertext length and enforce a strict maximum before allocation.
- Locate the manifest nonce and ciphertext using checked arithmetic.
- Decrypt/authenticate the manifest before trusting chunk count or plaintext length.
- Verify the chunk-region byte length equals the exact expected sum of each plaintext chunk length plus its 16-byte tag.
- Verify the declared chunk count equals ceil(plaintext_length / chunk_size).
- Reject zero-length, oversized, malformed, or inconsistent records.

## 4. Import integrity verification

During initial streaming encryption:
- Compute SHA-256 over the source plaintext bytes.
- Encrypt each chunk and write sequentially to an app-private temporary container.
- Build and encrypt the manifest only after EOF and all lengths/counts are known.
- Flush and sync the completed temporary file.

Before commit:
- Re-open the encrypted temporary file using the production reader.
- Authenticate the header/manifest, unwrap the DEK, decrypt every chunk, and compute SHA-256 again.
- Compare exact byte count, chunk count, and digest with the authenticated manifest.
- Any failure rejects the container and prevents source deletion.

## 5. Playback and random access

- The production reader should expose a bounded-memory authenticated chunk reader.
- Video playback should use a custom read-only Media3/ExoPlayer DataSource that decrypts and authenticates chunks on demand. It must not create a plaintext full-video copy on shared storage.
- Random seeking maps byte offsets to chunk indices; a requested chunk is returned only after its GCM tag verifies.
- Photo decoding should consume an authenticated stream or a tightly controlled temporary file that is removed on lock/close. Do not persist plaintext image caches.
- Decrypted bytes must not be returned from a chunk until that chunk's authentication tag passes.

## 6. Manifest and thumbnail protection

- Manifest encryption uses K_META, separate from the per-file DEK and K_WRAP.
- Each encrypted thumbnail should use a dedicated derived key such as HKDF-SHA-256(DEK, salt=file_id, info="OfflineMediaVault/v1/thumbnail", L=32) and a fresh random 12-byte nonce.
- Thumbnail AAD binds file_id, thumbnail format version, and thumbnail dimensions.
- Thumbnail plaintext exists only in memory while rendering. On-disk thumbnail files are encrypted.
- The database stores only opaque IDs, encrypted blob locations, and non-sensitive transaction states.

## 7. Required test vectors and adversarial tests

Before production implementation, create deterministic test vectors for:
- Header serialization and strict parser rejection.
- Password KDF and VMK wrapping.
- DEK wrapping and unwrapping.
- One-chunk, multi-chunk, and partial-last-chunk files.
- Manifest encryption and parsing.
- Wrong password, wrong key, altered header, altered nonce, altered ciphertext, altered tag.
- Chunk swapping, duplicate chunks, missing chunks, truncation, appended garbage, malformed footer, oversized lengths, integer overflow.
- Wrong file ID and changed AAD.
- Restarted import with a fresh DEK after interrupted writes.
- Exact plaintext length and SHA-256 match after full decrypt/readback.

No container format should be used for personal data until the tests above pass on supported Android devices and the format has been reviewed.
