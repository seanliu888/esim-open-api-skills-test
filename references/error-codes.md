# Open API 错误码说明

Open API 响应通过业务字段 `code` 表示成功或失败。已处理的 Open API 异常会返回 HTTP 200，响应体为 `OpenApiResponse`。

## 响应格式

```json
{
  "code": "100005",
  "message": "signature mismatch",
  "data": null
}
```

`code = "000000"` 表示成功。

## 通用错误码

| 错误码 | message | 含义 | 排查方式 |
|---|---|---|---|
| `000000` | `ok` | 成功 | 读取 `data`。 |
| `000400` | `bad request` | 通用请求错误 | 检查 JSON 格式和必填字段。 |
| `000401` | `unauthorized` | 用户上下文缺失或无效 | 检查 Access Key、合作伙伴状态和认证请求头。 |
| `000404` | `resource not found` | 资源不存在 | 检查订单编码、订单单元编码、ICCID 或套餐编码。 |
| `000500` | `internal server error` | 系统内部错误 | 重试，或携带请求信息联系技术支持。 |

## 认证错误码

| 错误码 | message | 含义 | 排查方式 |
|---|---|---|---|
| `100001` | `required signature fields are missing` | 一个或多个签名请求头为空或缺失 | 发送 `X-Access-Key`、`X-Timestamp`、`X-Nonce`、`X-Signature`。 |
| `100002` | `timestamp must be epoch seconds` | `X-Timestamp` 不是正数 Unix 秒级时间戳 | 传秒级时间戳，不要传毫秒。 |
| `100003` | `timestamp is expired` | 时间戳与服务端时间相差超过 60 分钟 | 同步客户端时间并重新生成签名。 |
| `100004` | `nonce replay detected` | 同一 access key、nonce、timestamp 被重复使用 | 每次请求生成新的 nonce。注意：当前代码里的重放存储逻辑是 stub，始终返回通过。 |
| `100005` | `signature mismatch` | HMAC-SHA256 结果与 `X-Signature` 不一致 | 检查 `accessSecret`、签名原文、UTF-8 编码和小写 hex 输出。 |
| `100006` | `API config invalid` | Access Key 不存在或 API 配置未启用 | 检查合作伙伴 API 配置。 |
| `100007` | `invalid request address: not whitelisted` | 调用方 IP 不在白名单 | 将调用方 IP 或 CIDR 加入白名单。 |
| `100008` | `invalid parameter` | 参数校验失败 | 检查缺失或非法请求字段。 |
| `100009` | `the system is busy, please try again later` | 系统繁忙 | 退避重试。 |

## 业务错误码

| 错误码 | message | 含义 | 排查方式 |
|---|---|---|---|
| `200001` | `abnormal account` | 合作伙伴账号被禁用或不存在 | 联系管理员检查合作伙伴账号状态。 |
| `200002` | `insufficient balance` | 账户余额不足，无法完成订单扣款 | 查询余额或充值后重试。 |
| `200003` | `order amount mismatch` | 传入的 `amount` 与系统计算金额不一致 | 重新查询套餐/加油包价格，或不传 `amount`。 |
| `200004` | `esim not found` | ICCID 不存在或当前合作伙伴不可见 | 检查 ICCID 是否正确以及归属关系。 |
| `200005` | `resource mismatch` | 资源不属于当前合作伙伴或与请求上下文不匹配 | 检查 `orderUnitCode`、`topUpCode`、套餐或 ICCID。 |
| `200006` | `only success order unit can be refunded` | 只有成功的订单单元可以退款 | 先查询订单并检查 unit 的 `status`。 |
| `200007` | `already refunded` | 退款已在处理中或已经完成 | 重试前先查询订单状态。 |
| `200008` | `refund not supported` | 当前订单单元不支持退款 | 联系支持或避免对该资源发起退款。 |
| `200009` | `package order not delivered` | 套餐订单尚未交付 | 等待交付完成或重新查询订单。 |
| `200010` | `package order not activated` | 套餐订单尚未激活 | 需要套餐激活后再执行依赖激活状态的操作。 |
| `200012` | `transaction ID format is invalid` | 客户交易 ID 格式不合法 | 确保 `transactionId` 最长 128 个字符，并且只包含英文字母、数字和下划线。 |

## 备注

- `@Valid` 参数校验失败会返回 `100008`，message 形如 `invalid parameter: packageList`。
- `/api/open/` 路径下的内部业务异常会映射为上表 Open API 业务错误码。
- 未知业务异常会映射为 `000500`。
