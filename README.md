# utils-pkg

[![Go Reference](https://pkg.go.dev/badge/github.com/iwen-conf/utils-pkg.svg)](https://pkg.go.dev/github.com/iwen-conf/utils-pkg)
[![Go Version](https://img.shields.io/badge/Go-1.24%2B-00ADD8?style=flat-square&logo=go)](go.mod)
[![Release](https://img.shields.io/badge/Release-v0.7.0-1f6f54?style=flat-square)](https://github.com/iwen-conf/utils-pkg/releases/tag/v0.7.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Docs](https://img.shields.io/badge/文档中心-docs.iluwen.cn-1877f2?style=flat-square)](https://docs.iluwen.cn/utils-pkg/overview)

面向 Go 1.24+ 业务工程的基础工具库，遵循**构造期快速失败（Fail-Fast）**、**标准错误链（`%w` + `errors.Is` / `errors.As`）**与**安全默认边界**原则。

> 版本状态：`Version()` = `v0.7.0`。许可证：[MIT](LICENSE) © 2025-2026 iwen-conf。

## 模块概览

| 模块 | 职责与核心安全边界 | 文档 |
| :--- | :--- | :--- |
| [`jwt`](jwt/) | HS256 令牌签发与 `kid` 多密钥轮换、不可变配置、归一化业务身份 `Identity`、Access/Refresh 严格用途隔离、原子 Refresh Rotation 防重放、Token/Session 双级可插拔吊销、SHA-256 键 O(1) 验证缓存与按需清理 | [jwt/使用说明.md](jwt/使用说明.md) |
| [`crypto`](crypto/) | AES-GCM 认证加密（`Encryptor` 统一包含 AAD 上下文绑定）、Argon2id / scrypt / bcrypt 密码哈希（全 fail-fast 构造与参数上界校验）、并发安全密码策略 | [crypto/使用说明.md](crypto/使用说明.md) |
| [`signedurl`](signedurl/) | 绑定 HTTP Method / Scheme / Host / Path / Query 的 v2 HMAC-SHA256 签名 URL，32 字节密钥下限，强制 `_exp` 过期控制 | [signedurl/使用说明.md](signedurl/使用说明.md) |
| [`pagination`](pagination/) | 游标分页（`Base64JSONCodec` / 防篡改 `HMACCodec` 与泛型 `EncodeCursor`/`DecodeCursor`）及防溢出偏移量分页（`OffsetRequest` / `OffsetResponse`） | [pagination/使用说明.md](pagination/使用说明.md) |
| [`captcha`](captcha/) | 基于 `crypto/rand` 的验证码生成与恒定时间比对（库不持有 TTL、限流与消费状态，空值永不通过） | [captcha/使用说明.md](captcha/使用说明.md) |
| [`ptr`](ptr/) | 纯泛型指针构造与安全解引用（`Of`、`Value`、`Deref`、`Zero`） | [ptr/使用说明.md](ptr/使用说明.md) |
| [`slice`](slice/) | 保持顺序且不共享底层数组的泛型切片集合运算（`Unique`、`Union`、`Intersection`、`Difference`、`Filter`、`Map`、`Reduce`、`Sort`） | [slice/使用说明.md](slice/使用说明.md) |
| [`useragent`](useragent/) | 启发式浏览器名称/版本提取与懒初始化强类型分片缓存（仅用于展示/统计，**不可用于安全或权限判定**） | [useragent/使用说明.md](useragent/使用说明.md) |

完整破坏性变更与升级指引请参阅 [MIGRATION.md](MIGRATION.md) 与 [CHANGELOG.md](CHANGELOG.md)。

---

## 安装

```bash
go get github.com/iwen-conf/utils-pkg
```

---

## 核心模块快速上手

### 1. JWT 认证生命周期（`jwt`）

```go
package main

import (
	"context"
	"fmt"

	"github.com/iwen-conf/utils-pkg/jwt"
)

func main() {
	// 密钥至少 32 字节（生产环境请从 KMS 或环境变量加载高熵密钥）
	tm, err := jwt.NewTokenManager("0123456789abcdef0123456789abcdef")
	if err != nil {
		panic(err)
	}
	defer tm.Shutdown()

	ctx := context.Background()

	// 1. 登录：基于归一化业务身份签发 Access + Refresh 令牌对
	pair, err := tm.IssueTokenPair(jwt.Identity{
		Subject:   "user-1001",
		ActorType: "user",
		TenantID:  "tenant-acme",
		Roles:     []string{"editor"},
		Scopes:    []string{"docs:write"},
	})
	if err != nil {
		panic(err)
	}

	// 2. 鉴权：一步验证 AccessToken（自动拒绝 RefreshToken）并还原 Identity
	identity, _, err := tm.Authenticate(ctx, pair.AccessToken)
	if err != nil {
		panic(err)
	}
	fmt.Println("当前用户:", identity.Subject, identity.ActorType)

	// 3. 刷新：一次性消费旧 RefreshToken 并轮换出新令牌对（重放旧令牌将自动封禁整个会话）
	rotated, err := tm.RefreshTokenPair(ctx, pair.RefreshToken)
	if err != nil {
		panic(err)
	}

	// 4. 注销：按会话 ID 或令牌吊销整个登录会话
	if err := tm.RevokeSessionByID(ctx, rotated.SessionID); err != nil {
		panic(err)
	}
}
```

### 2. AES-GCM 认证加密与 Argon2id 密码哈希（`crypto`）

```go
package main

import (
	"fmt"

	"github.com/iwen-conf/utils-pkg/crypto"
)

func main() {
	key, err := crypto.GenerateRandomBytes(32)
	if err != nil {
		panic(err)
	}

	enc, err := crypto.NewAESEncryptor(key)
	if err != nil {
		panic(err)
	}

	// 使用 AAD 将密文绑定到具体用户记录，防止密文跨行替换
	aad := []byte("user:1001")
	ct, err := enc.EncryptWithAAD([]byte("sensitive-payload"), aad)
	if err != nil {
		panic(err)
	}
	pt, err := enc.DecryptWithAAD(ct, aad)
	if err != nil {
		panic(err)
	}
	fmt.Println(string(pt))

	// Argon2id 密码哈希与校验
	hasher, err := crypto.NewArgon2Hasher(crypto.DefaultArgon2Params())
	if err != nil {
		panic(err)
	}
	hash, err := hasher.Hash([]byte("Str0ng!Passphrase"))
	if err != nil {
		panic(err)
	}
	ok, err := hasher.Verify([]byte(hash), []byte("Str0ng!Passphrase"))
	fmt.Println("密码匹配:", ok, err)
}
```

### 3. 泛型指针与验证码辅助（`ptr` / `captcha`）

```go
nick := ptr.Of("Alice")
fmt.Println(ptr.Deref(nick, "Guest"))

code, err := captcha.Generate6()
if err == nil && captcha.Validate(code, code) {
	fmt.Println("验证码校验通过（请务必在业务侧配合短 TTL、尝试次数限制与验证后立即消费）")
}
```

---

## 质量门禁

```bash
go test -count=1 ./...
go test -race -count=1 ./...
go vet ./...
go mod verify
go mod tidy -diff
bash .github/scripts/check-coverage.sh
go run golang.org/x/vuln/cmd/govulncheck@v1.6.0 ./...
```

---

## 关于维护者（小榕树工作室 · Banyan Studio）

本库由 [小榕树信息技术服务工作室（Banyan Studio / iwen-conf）](https://www.iluwen.cn/) 长期维护，并应用于工作室多套 Go 1.26 显式分层业务工程中：

- **在线模块文档**：[https://docs.iluwen.cn/utils-pkg/overview](https://docs.iluwen.cn/utils-pkg/overview)
- **旗舰授权引擎（Authgebra）**：如果你正在构建需要统一 RBAC / ABAC / ReBAC 与 10 万级亚毫秒列表过滤的后端系统，欢迎体验我们基于 Rust 关系代数研发的 [Authgebra 在线 WASM 沙箱](https://authgebra.iluwen.cn/#sandbox) 与 [官方下载中心](https://releases.iluwen.cn/)。

---

## 许可证

[MIT](LICENSE) © 2025-2026 iwen-conf。
