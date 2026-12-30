# wang-kdf

English | [简体中文](README-CN.md)

PBKDF2-HMAC-SHA256 key derivation following RFC 8018 construction. Canonical import alias `Kdf`. Uses compiler-owned `Crypto.Pbkdf2Sha256Hex` for the first 32-byte block, `Crypto.HmacSha256Hex` and embedded `Binary` operations for additional blocks. No user C toolchain or extra Git dependency.

`Pbkdf2Sha256Hex(passwordHex,saltHex,iterations,dkLen)` accepts exact even ASCII hex (both cases, no whitespace); `Pbkdf2Sha256Text` uses UTF-8 text bytes. Empty input is mathematically permitted, not recommended credentials. Password and salt each ≤4096 bytes; output 1–1024 bytes, iterations 1–1,000,000 and total `iterations × ceil(dkLen/32)` ≤2,000,000 HMAC operations. Invalid or over-budget admission returns empty string before derivation, never clips cost or output. These are resource guards, not recommended password policy, constant-time/audit guarantee, or full credential storage.

Current primary `CWANG=0`, compiler `c2046ad7fb3379e1064d6d570e99e9eaf703db36ca618f43687f6863025a7278`, strict ownership 2/55/4, source VM 3/3 (known SHA256 vectors, Python `hashlib.pbkdf2_hmac` independent 4096, 65-byte multi-block, empty, UTF-8, binary, malformed/cost boundaries). No real credentials or cross-target qualification.

```sh
CWANG=0 wang check . --ownership
CWANG=0 wang test tests/Kdf.test.wang --strict -j 1
```
