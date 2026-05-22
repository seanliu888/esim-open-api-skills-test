# 签名算法详解

## 签名流程

```
原始请求信息 → 构造规范字符串 → HMAC-SHA256 签名 → 十六进制编码 → 放入 X-Signature 请求头
```

## 1. 构造规范字符串（Canonical String）

格式：`{timestamp}|{nonce}|{accessKey}`

示例：
```
1716200000|K7f8G9h1abcDEF2|ac_demo_key
```

## 2. 计算 HMAC-SHA256

- 使用 `accessSecret`（不是 accessKey）作为 HMAC 密钥
- 规范字符串和密钥都使用 **UTF-8** 编码
- 输出为**小写十六进制字符串**（长度 64 字符）

> ⚠️ **签名有效期 1 小时**：服务端校验时间戳与当前时间的偏差不超过 ±60 分钟。每次请求都必须重新生成 `timestamp`、`nonce` 和 `signature`，切勿复用旧值，否则会触发 `100003`（时间戳超时）或 `100004`（Nonce 重放）错误。

## 3. curl + openssl 签名（推荐）

使用本地 `curl` + `openssl` 直接生成签名并发起请求：

```bash
# 配置ACCESS_KEY="ac_demo_key"
ACCESS_SECRET="sk_demo_secret"

# 生成时间戳和随机 nonceTIMESTAMP=$(date +%s)
NONCE=$(python3 -c "import secrets,string; print(''.join(secrets.choice(string.ascii_letters+string.digits) for _ in range(16)))")

# 构造规范字符串并签名
CANONICAL="${TIMESTAMP}|${NONCE}|${ACCESS_KEY}"
SIGNATURE=$(echo -n "$CANONICAL" | openssl dgst -sha256 -hmac "$ACCESS_SECRET" | awk '{print $NF}')

# 发起请求
curl -s -X POST "{api_base_url}/api/open/v1/package/search" \
  -H "Content-Type: application/json" \
  -H "X-Access-Key: ${ACCESS_KEY}" \
  -H "X-Timestamp: ${TIMESTAMP}" \
  -H "X-Nonce: ${NONCE}" \
  -H "X-Signature: ${SIGNATURE}" \
  -d '{"page": 1, "limit": 10}' | python3 -m json.tool
```

> 依赖：`curl`、`openssl`、`python3`（仅用于生成随机 nonce）
> 若系统无 `python3`，可用 `openssl rand -hex 8` 替代 nonce 生成。

## 4. Python 完整实现（备选）

```python
import hmac
import hashlib
import time
import secrets
import string
import requests

def generate_openapi_headers(access_key: str, access_secret: str) -> dict:
    """
    生成 esim-api Open API 认证请求头
    
    Args:
        access_key: 合作伙伴 Access Key
        access_secret: 合作伙伴 Access Secret
    
    Returns:
        包含 4 个认证头的字典
    """
    timestamp = int(time.time())
    nonce = ''.join(secrets.choice(string.ascii_letters + string.digits) for _ in range(16))
    
    # 构造规范字符串
    canonical = f"{timestamp}|{nonce}|{access_key}"
    
    # HMAC-SHA256 签名
    signature = hmac.new(
        access_secret.encode('utf-8'),
        canonical.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return {
        "X-Access-Key": access_key,
        "X-Timestamp": str(timestamp),
        "X-Nonce": nonce,
        "X-Signature": signature,
        "Content-Type": "application/json"
    }

# 使用示例
if __name__ == "__main__":
    ACCESS_KEY = "ac_demo_key"
    ACCESS_SECRET = "sk_demo_secret"
    
    headers = generate_openapi_headers(ACCESS_KEY, ACCESS_SECRET)
    
    resp = requests.post(
        "{api_base_url}/api/open/v1/package/search",
        json={"page": 1, "limit": 10},
        headers=headers
    )
    print(resp.json())
```

> 适用于脚本化/自动化场景，本地有 `curl` 时优先使用上方 curl 示例。

## 5. Java 实现参考

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public class OpenApiSigner {
    public static String sign(String timestamp, String nonce, String accessKey, String accessSecret) throws Exception {
        // 构造规范字符串
        String canonical = String.join("|", timestamp, nonce, accessKey);
        
        // HMAC-SHA256
        Mac mac = Mac.getInstance("HmacSHA256");
        SecretKeySpec key = new SecretKeySpec(accessSecret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
        mac.init(key);
        byte[] rawHmac = mac.doFinal(canonical.getBytes(StandardCharsets.UTF_8));
        
        // 转十六进制
        return HexFormat.of().encodeHex(rawHmac);
    }
}
```

## 6. 常见错误排查

| 错误 | 原因 | 解决方法 |
|------|------|----------|
| `SIGNATURE_MISMATCH` | 签名不匹配 | 检查 accessSecret 是否正确；检查规范字符串格式是否为 `{ts}|{nonce}|{key}` |
| `MISSING_SIGNATURE` | 缺少签名头 | 检查 4 个请求头是否全部携带 |
| `NONCE_REPLAYED` | Nonce 重放 | 每次请求必须使用不同的 nonce |
| `SIGNATURE_EXPIRED` | 时间戳超时 | 检查服务器时间；允许 ±60 分钟偏差 |

## 7. 调试技巧

开启 debug 日志查看服务端收到的签名原文（在配置文件中设置）：

```yaml
logging:
  level:
    com.nxcloud.esimapi.auth: DEBUG
```

服务端日志会打印：
```
Canonical text: 1716200000|K7f8G9h1...|ac_demo_key
Expected signature: a1b2c3d4...
Received signature: x9y8z7...
```
