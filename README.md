# Offline Media Vault

A standalone Android vault for **photos and videos only**. The goal is fully offline, local encrypted storage with careful import, verification, and restore behavior.

## Security principles

- No cloud account, sync service, or network dependency.
- The vault password is essential: losing it means losing access to the encrypted media permanently.
- No recovery key or password-reset backdoor.
- Media must be encrypted and verified before the original is deleted.
- Large videos must be processed in bounded-memory chunks.
- Filenames, thumbnails, indexes, and metadata must not leak outside protected storage.
- Security claims will be backed by tests and documented limitations.

## Project status

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for the complete staged execution plan, security requirements, acceptance criteria, and current progress.\n\nDesign and research documents:\n- [Security architecture draft](SECURITY_DESIGN.md)\n- [Encrypted media container format proposal](FORMAT_SPEC.md)\n- [Filen source and license review](FILEN_RESEARCH.md)

Current development branch: `work/project-foundation`

The `main` branch is the stable baseline. No implementation changes will be merged into `main` without explicit approval.

## Important

This project is not yet ready for storing personal files. Cryptographic design, implementation, and security testing must be completed before any production use.
