# Open API 签名说明

生成或排查 Open API 认证请求头时使用本文件。

## 必需请求头

| Header | 说明 |
|---|---|
| `X-Access-Key` | 合作伙伴 API Access Key。 |
| `X-Timestamp` | Unix 秒级时间戳，必须大于 0；不要传毫秒。 |
| `X-Nonce` | 随机字符串；每次请求都重新生成。 |
| `X-Signature` | 小写 HMAC-SHA256 十六进制签名。 |

## 签名算法

构造签名原文：

```text
{timestamp}|{nonce}|{accessKey}
```

然后计算：

```text
HMAC_SHA256(canonicalText, accessSecret)
```

将 HMAC 原始字节编码为小写十六进制。签名原文和 `accessSecret` 都使用 UTF-8。

签名原文示例：

```text
1716200000|K7f8G9h1abcDEF2|ac_demo_key
```

## 服务端校验规则

- 服务端校验所有以 `/api/open/` 开头的路径。
- `X-Timestamp` 必须能解析为 Unix 秒级时间戳，并且大于 0。
- 时间戳允许 60 分钟偏差。
- Access Key 必须存在，且合作伙伴 API 状态必须启用。
- 配置了 IP 白名单时会校验调用方 IP；支持精确 IPv4 和 CIDR。
- 签名比较使用常量时间比较。
- 当前代码里的 nonce 重放存储逻辑是 stub，始终返回通过；但错误码 `100004` 已存在。

## curl + openssl

```bash
ACCESS_KEY="ac_demo_key"
ACCESS_SECRET="sk_demo_secret"
TIMESTAMP=$(date +%s)
NONCE=$(python3 -c "import secrets,string; print(''.join(secrets.choice(string.ascii_letters+string.digits) for _ in range(16)))")
CANONICAL="${TIMESTAMP}|${NONCE}|${ACCESS_KEY}"
SIGNATURE=$(printf "%s" "$CANONICAL" | openssl dgst -sha256 -hmac "$ACCESS_SECRET" | awk '{print $NF}')

curl -s -X POST "{api_base_url}/api/open/v1/package/search" \
  -H "Content-Type: application/json" \
  -H "X-Access-Key: ${ACCESS_KEY}" \
  -H "X-Timestamp: ${TIMESTAMP}" \
  -H "X-Nonce: ${NONCE}" \
  -H "X-Signature: ${SIGNATURE}" \
  -d '{"page":1,"limit":10}'
```

如果没有 `python3`，可以用 openssl 生成 nonce：

```bash
NONCE=$(openssl rand -hex 8)
```

## Python

```python
import hashlib
import hmac
import secrets
import string
import time

def generate_openapi_headers(access_key: str, access_secret: str) -> dict:
    timestamp = str(int(time.time()))
    alphabet = string.ascii_letters + string.digits
    nonce = "".join(secrets.choice(alphabet) for _ in range(16))
    canonical = f"{timestamp}|{nonce}|{access_key}"
    signature = hmac.new(
        access_secret.encode("utf-8"),
        canonical.encode("utf-8"),
        hashlib.sha256,
    ).hexdigest()
    return {
        "Content-Type": "application/json",
        "X-Access-Key": access_key,
        "X-Timestamp": timestamp,
        "X-Nonce": nonce,
        "X-Signature": signature,
    }
```

## Java

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;

public final class OpenApiSigner {
    public static String sign(String timestamp, String nonce, String accessKey, String accessSecret) throws Exception {
        String canonical = String.join("|", timestamp, nonce, accessKey);
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(accessSecret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        byte[] raw = mac.doFinal(canonical.getBytes(StandardCharsets.UTF_8));
        StringBuilder hex = new StringBuilder(raw.length * 2);
        for (byte b : raw) {
            hex.append(String.format("%02x", b));
        }
        return hex.toString();
    }
}
```

## 排查清单

| 现象 | 检查项 |
|---|---|
| `100001` | 四个签名请求头是否都存在且非空。 |
| `100002` | `X-Timestamp` 是否为秒级时间戳，而不是毫秒。 |
| `100003` | 客户端时间是否准确，签名是否为本次请求重新生成。 |
| `100005` | 签名原文是否严格为 `{timestamp}|{nonce}|{accessKey}`，密钥是否使用 `accessSecret` 而不是 `accessKey`。 |
| `100006` | Access Key 是否存在，API 状态是否启用。 |
| `100007` | 调用方 IP 是否匹配合作伙伴 API 白名单。 |
