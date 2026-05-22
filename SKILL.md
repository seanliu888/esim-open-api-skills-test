---
name: esim-open-api
description: esim-api Open API 接口调用技能。当用户需要调用 esim-api 的 Open API 接口（路径以 /api/open/ 开头）时使用。包含认证签名生成、请求头构造、接口列表和调用示例。触发词：Open API、open api、签名、signature、X-Access-Key、/api/open/。
---

# esim-open-api Skill

调用 esim-api Open API 的完整指南，包括认证签名、请求构造和接口说明。

## 配置

> 修改域名时，只需修改下方的 `api_base_url`，所有示例会自动引用该值。

- **api_base_url**: `https://testesimapi.esimtours.com`

调用时将所有示例中的 `{api_base_url}` 替换为上述实际地址。

---

调用 esim-api Open API 的完整指南，包括认证签名、请求构造和接口说明。

## 认证机制

所有 `/api/open/` 路径的请求必须在请求头中携带签名信息。

### 请求头（必需）

| Header | 说明 | 示例 |
|--------|------|------|
| `X-Access-Key` | 合作伙伴 Access Key | `ac_demo_key` |
| `X-Timestamp` | Unix 时间戳（秒） | `1716200000` |
| `X-Nonce` | 随机字符串，防重放 | `K7f8G9h1...`（16位随机） |
| `X-Signature` | HMAC-SHA256 签名 | 见下方生成逻辑 |

### 签名算法

签名原文格式：

```
{timestamp}|{nonce}|{accessKey}
```

用 `accessSecret` 对原文做 **HMAC-SHA256**，结果转 **十六进制字符串**。

> ⚠️ **签名有效期 1 小时**：时间戳超过当前时间 ±60 分钟的请求会被拒绝（错误码 `100003`）。因此每次请求都应重新生成 `timestamp`、`nonce` 和 `signature`，不要复用旧的签名参数。

### curl 调用示例（推荐）

```bash
ACCESS_KEY="ac_demo_key"
ACCESS_SECRET="sk_demo_secret"
TIMESTAMP=$(date +%s)
NONCE=$(python3 -c "import secrets,string; print(''.join(secrets.choice(string.ascii_letters+string.digits) for _ in range(16)))")
CANONICAL="${TIMESTAMP}|${NONCE}|${ACCESS_KEY}"
SIGNATURE=$(echo -n "$CANONICAL" | openssl dgst -sha256 -hmac "$ACCESS_SECRET" | awk '{print $NF}')

curl -X POST "{api_base_url}/api/open/v1/package/search" \
  -H "Content-Type: application/json" \
  -H "X-Access-Key: ${ACCESS_KEY}" \
  -H "X-Timestamp: ${TIMESTAMP}" \
  -H "X-Nonce: ${NONCE}" \
  -H "X-Signature: ${SIGNATURE}" \
  -d '{"page": 1, "limit": 10}'
```

### Python 签名示例（备选）

```python
import hmac
import hashlib
import time
import secrets
import string

def generate_signature(access_key, access_secret):
    timestamp = int(time.time())
    nonce = ''.join(secrets.choice(string.ascii_letters + string.digits) for _ in range(16))
    
    canonical = f"{timestamp}|{nonce}|{access_key}"
    signature = hmac.new(
        access_secret.encode('utf-8'),
        canonical.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return {
        "X-Access-Key": access_key,
        "X-Timestamp": str(timestamp),
        "X-Nonce": nonce,
        "X-Signature": signature
    }

# 使用示例
headers = generate_signature("ac_demo_key", "sk_demo_secret")
headers["Content-Type"] = "application/json"

import requests
resp = requests.post(
    "{api_base_url}/api/open/v1/package/search",
    json={"page": 1, "limit": 10},
    headers=headers
)
print(resp.json())
```

> 若本地有 `curl` + `openssl`，优先使用上方 curl 示例；Python 适用于脚本化场景。

## 接口列表

| 方法 | 路径 | 说明 | 详见 |
|------|------|------|------|
| POST | `/api/open/v1/package/search` | 分页查询套餐 | §1 |
| POST | `/api/open/v1/esim/search` | 查询 eSIM | §2.1 |
| POST | `/api/open/v1/esim/topup/search` | 查询可用加油包 | §2.2 |
| POST | `/api/open/v1/order/search` | 查询订单 | §3.1 |
| POST | `/api/open/v1/order/package` | 创建套餐订单 | §3.2 |
| POST | `/api/open/v1/order/topup` | 购买加油包 | §3.3 |
| POST | `/api/open/v1/order/refund` | 取消订单 | §3.4 |
| POST | `/api/open/v1/balance/query` | 查询余额 | §4 |

> 详细请求/响应字段见 `references/openapi-endpoints.md`。

## 错误码

| 错误码 | 说明 | 类型 |
|--------|------|------|
| `000400` | 请求参数错误 | 通用 |
| `000401` | 未认证（token 为空） | 通用 |
| `000404` | 资源不存在 | 通用 |
| `000500` | 系统内部错误 | 通用 |
| `100001` | 缺少签名请求头 | 认证 |
| `100002` | 时间戳格式错误（必须为 Unix 秒） | 认证 |
| `100003` | 时间戳超时（允许 ±60 分钟） | 认证 |
| `100004` | Nonce 重放攻击检测 | 认证 |
| `100005` | 签名验证失败 | 认证 |
| `100006` | API 配置无效（AccessKey 不存在或未启用） | 认证 |
| `100007` | 请求 IP 不在白名单 | 认证 |
| `100008` | 参数无效 | 认证 |
| `200001` | 账户异常 | 业务 |
| `200002` | 系统繁忙，请稍后重试 | 业务 |

## 注意事项

- **时间戳容差**：允许 ±60 分钟偏差（即签名有效期 1 小时），超时请求会被拒绝（错误码 `100003`）
- **每次请求都应重新生成签名**：不要复用旧的 timestamp/nonce/signature，否则会触发 `100003`（超时）或 `100004`（Nonce 重放）
- **Nonce 重放**：同一 `accessKey + nonce + timestamp` 组合只能使用一次
- **IP 白名单**：若配置了 IP 白名单，请求 IP 必须匹配（支持 CIDR 格式如 `192.168.1.0/24`）
- **Content-Type**：POST 请求必须带 `Content-Type: application/json`
- 获取 `accessKey` / `accessSecret`：在管理端配置合作伙伴 API 记录

## 参考文件

- 签名算法详解：`references/signature.md`
- 完整接口列表（含字段定义）：`references/openapi-endpoints.md`
- 错误码说明：`references/error-codes.md`
