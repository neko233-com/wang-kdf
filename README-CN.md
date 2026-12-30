# wang-kdf

[English](README.md) | 简体中文

PBKDF2-HMAC-SHA256（RFC 8018 构造），规范别名 `Kdf`。首个 32 字节块使用编译器内建 `Crypto.Pbkdf2Sha256Hex`，后续块使用内建 HMAC / Binary；无需用户安装 C 工具链或其他 Git 依赖。

`Pbkdf2Sha256Hex` 只接收合法偶数长度 ASCII hex（可大小写，无空白）；`Pbkdf2Sha256Text` 使用 UTF-8 原始字节。密码与盐各 ≤4096 字节、输出 1–1024 字节、迭代 1–1,000,000，总 HMAC 次数 `iterations × ceil(dkLen/32)` ≤2,000,000。非法输入或超限直接返回空字符串，不偷偷减少成本或输出。上述仅为资源防护，不是密码安全参数推荐，也不宣称完整凭据库或安全审计。

当前主平台 `CWANG=0` 严格所有权与合成源 VM 测试 3/3；独立 Python 标准库验证 4096 次迭代、65 字节多块、空输入、UTF-8、二进制与拒绝边界，无真实凭据或其他平台签收。
