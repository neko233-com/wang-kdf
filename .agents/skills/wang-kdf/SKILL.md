---
name: wang-kdf
description: "Derive keys with PBKDF2-HMAC-SHA256 using explicit cost and output length."
---

<!-- wang-library-agent-skill:v1 -->
# wang-kdf

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-kdf`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `0a1d1e6456e6a46f84a71ab500bd1577fa40bd86` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `kdf = { git = "https://github.com/neko233-com/wang-kdf", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import kdf;`. Do not silently update an existing lock.

## Choose the API

`Pbkdf2Sha256Hex`, `Pbkdf2Sha256Text`

- Use trusted salt and reviewed iteration/output-size policy; validate against public test vectors only.

## Boundaries

- Primitive not audited complete credential store; never log keys or passwords, no deployment parameters inferred from tiny vectors.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Kdf.test.wang`.
- Example from repo root: `wang test tests/Kdf.test.wang --strict -j 1` and `wang test tests/Kdf.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
