---
name: esim-tours-open-api
description: eSIM TOURS Open API 接口调用技能。当用户需要调用、测试、编写文档、排查或生成 eSIM TOURS Open API 示例时使用，接口路径以 /api/open/ 开头。包含 HMAC-SHA256 认证请求头、签名生成、请求/响应字段说明、套餐/eSIM/订单/余额流程、错误码以及 curl/Python/Java 示例。触发词包括 eSIM TOURS Open API、Open API、open api、签名、signature、X-Access-Key、X-Signature、/api/open/、套餐查询、创建订单、加油包、退款、余额查询、eSIM 查询。
---

# eSIM TOURS Open API Skill

用于调用或说明 eSIM TOURS Open API 接口。

## 配置

- `api_base_url`: `https://testesimapi.esimtours.com`

调用时将示例中的 `{api_base_url}` 替换为实际环境地址。

## 核心规则

- 所有 Open API 接口都使用 `POST`。
- 所有接口路径都以 `/api/open/v1` 开头。
- 所有请求都应发送 `Content-Type: application/json`；`/balance/query` 无请求体，但也可以带该请求头。
- 所有 `/api/open/` 路径都必须携带下方签名请求头。
- Open API 错误以 `OpenApiResponse` JSON 返回，业务层通过 `code` 判断；当前已处理的 Open API 异常返回 HTTP 200。

## 认证

必需请求头：

| Header | 必填 | 说明 |
|---|---:|---|
| `X-Access-Key` | 是 | 合作伙伴 API Access Key。 |
| `X-Timestamp` | 是 | Unix 秒级时间戳。 |
| `X-Nonce` | 是 | 随机字符串；每次请求都重新生成。 |
| `X-Signature` | 是 | 小写 HMAC-SHA256 十六进制签名。 |

签名原文：

```text
{timestamp}|{nonce}|{accessKey}
```

使用 `accessSecret` 对签名原文做 HMAC-SHA256，结果编码为小写十六进制字符串。

时间戳允许 60 分钟偏差。每次请求都生成新的 timestamp、nonce 和 signature。完整示例见 `references/signature.md`。

## curl 快速示例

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

## 接口索引

| 方法 | 路径 | 用途 | 详情 |
|---|---|---|---|
| POST | `/api/open/v1/package/search` | 查询生效套餐 | `references/openapi-endpoints.md` 第 1 节 |
| POST | `/api/open/v1/esim/search` | 查询合作伙伴 eSIM | `references/openapi-endpoints.md` 第 2.1 节 |
| POST | `/api/open/v1/esim/topup/search` | 根据 ICCID 查询可用加油包 | `references/openapi-endpoints.md` 第 2.2 节 |
| POST | `/api/open/v1/order/search` | 查询合作伙伴订单 | `references/openapi-endpoints.md` 第 3.1 节 |
| POST | `/api/open/v1/order/package` | 创建套餐订单 | `references/openapi-endpoints.md` 第 3.2 节 |
| POST | `/api/open/v1/order/topup` | 创建加油包订单 | `references/openapi-endpoints.md` 第 3.3 节 |
| POST | `/api/open/v1/order/refund` | 退款/取消订单单元 | `references/openapi-endpoints.md` 第 3.4 节 |
| POST | `/api/open/v1/balance/query` | 查询合作伙伴余额 | `references/openapi-endpoints.md` 第 4 节 |

## 参考文件

- 需要接口请求体、响应字段、订购/加油/退款流程时，读取 `references/openapi-endpoints.md`。
- 需要生成签名、排查认证问题或编写代码示例时，读取 `references/signature.md`。
- 需要解释 `code` 或排查失败原因时，读取 `references/error-codes.md`。
