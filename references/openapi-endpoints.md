# Open API 接口说明

所有接口都使用基础地址 `{api_base_url}`，并且都需要 `signature.md` 中说明的签名请求头。

## 通用格式

请求：

- Method: `POST`
- Content-Type: `application/json`
- Headers: `X-Access-Key`、`X-Timestamp`、`X-Nonce`、`X-Signature`

成功响应包装：

```json
{
  "code": "000000",
  "message": "ok",
  "data": {}
}
```

分页响应结构：

```json
{
  "page": 1,
  "limit": 10,
  "total": 100,
  "pages": 10,
  "data": []
}
```

通用分页请求字段：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---:|---:|---|
| `page` | integer | 否 | 1 | 页码，从 1 开始。 |
| `limit` | integer | 否 | 10 | 每页条数。 |

## 购买流程

1. 调用 `POST /api/open/v1/package/search` 查询套餐，保存 `packageCode`。
2. 调用 `POST /api/open/v1/order/package` 创建套餐订单。
3. 从响应中读取 `orderCode`、`transactionId`、`items[].units[].orderUnitCode`、`iccid` 以及交付/状态字段。
4. 可选：调用 `POST /api/open/v1/order/search` 查询订单状态。
5. 调用 `POST /api/open/v1/esim/topup/search`，用 `iccid` 查询可用加油包，保存 `topUpCode`。
   - 可选传入 `packageCode`，将可用加油包范围限定到指定套餐。
6. 调用 `POST /api/open/v1/order/topup`，用 `orderUnitCode` 和 `topUpCode` 购买加油包。
7. 调用 `POST /api/open/v1/esim/search`，用 `iccid` 查询 eSIM 详情。
8. 业务规则允许时，调用 `POST /api/open/v1/order/refund`，用 `orderUnitCode` 退款/取消订单单元。

创建订单时系统会自动扣减余额。是否提前查询余额由调用方自行决定。

## 1. 套餐接口

Controller: `PackageOpenController`

### 1.1 查询套餐

`POST /api/open/v1/package/search`

查询当前 Open API 合作伙伴可用的生效套餐。

请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `page` | integer | 否 | 页码，默认 1。 |
| `limit` | integer | 否 | 每页条数，默认 10。 |
| `packageCode` | string | 否 | 套餐编码。 |
| `type` | string | 否 | 套餐类型：`COUNTRY`、`REGION`、`GLOBAL`。 |
| `locationCode` | string | 否 | 覆盖位置编码，例如 `CN`。 |

示例：

```json
{
  "page": 1,
  "limit": 10,
  "type": "COUNTRY",
  "locationCode": "CN"
}
```

响应 `data.data[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `packageCode` | string | 套餐编码。 |
| `packageName` | string | 套餐名称。 |
| `type` | string | 套餐类型。 |
| `supportTopUp` | boolean | 是否支持加油包。 |
| `data` | long | 流量数值。 |
| `dataUnit` | string | 流量单位，例如 `GB`、`MB`。 |
| `limitType` | string | 流量限制类型：`IN_PERIOD` 表示整个有效期内共享总流量，`IN_DAY` 表示每日可用流量，并在有效期内每日更新。 |
| `duration` | integer | 有效期数值。 |
| `durationUnit` | string | 有效期单位，例如 `DAY`、`MONTH`。 |
| `currency` | string | 币种。 |
| `price` | decimal | 合作伙伴销售价。 |
| `retailPrice` | decimal | 建议零售价。 |
| `locations[]` | array | 覆盖国家和运营商。 |
| `topUps[]` | array | 可用加油包，字段同 `OpenTopUpVO`。 |

`locations[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `iso2` | string | 国家 ISO2 编码。 |
| `name` | string | 国家名称。 |
| `operators[]` | array | 国家下的运营商。 |
| `operators[].code` | string | 运营商编码。 |
| `operators[].name` | string | 运营商名称。 |
| `operators[].mcc` | string | MCC。 |
| `operators[].mnc` | string | MNC。 |

## 2. eSIM 接口

Controller: `EsimOpenController`

### 2.1 查询 eSIM

`POST /api/open/v1/esim/search`

查询当前合作伙伴拥有的 eSIM。

请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `page` | integer | 否 | 页码，默认 1。 |
| `limit` | integer | 否 | 每页条数，默认 10。 |
| `iccid` | string | 否 | ICCID 精确过滤。 |

响应 `data.data[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `iccid` | string | ICCID。 |
| `msisdn` | string | MSISDN。 |
| `imsi` | string | IMSI。 |
| `eid` | string | EID。 |
| `smdpStatus` | string | SM-DP 状态。 |
| `installCount` | integer | 安装次数。 |
| `installDevice` | string | 安装设备。 |
| `installTime` | string | 安装时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `activationCode` | string | LPA 激活码。 |
| `pin` | string | PIN。 |
| `puk` | string | PUK。 |
| `activatedTime` | string | 激活时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `expiredTime` | string | 过期时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `status` | string | eSIM 状态。 |
| `packages[]` | array | eSIM 上的套餐。 |

`packages[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderUnitCode` | string | 订单单元编码。 |
| `packageCode` | string | 套餐编码。 |
| `packageName` | string | 套餐名称。 |
| `data` | long | 套餐流量数值。 |
| `dataUnit` | string | 流量单位。 |
| `totalData` | decimal | 总流量。 |
| `totalUsedData` | decimal | 已用流量。 |
| `balanceData` | decimal | 剩余流量。 |
| `status` | string | 套餐/订单单元状态。 |
| `createTime` | string | 创建时间，格式 `yyyy-MM-dd HH:mm:ss`。 |

### 2.2 查询可用加油包

`POST /api/open/v1/esim/topup/search`

根据指定 ICCID 查询可购买的加油包。

请求体：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---:|---:|---|
| `iccid` | string | 是 | - | eSIM ICCID。 |
| `packageCode` | string | 否 | - | 套餐编码；传入时只查询该套餐下可购买的加油包。 |
| `page` | integer | 否 | 1 | 页码。 |
| `limit` | integer | 否 | 10 | 每页条数。 |

响应 `data.data[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `packageCode` | string | 加油包套餐编码。 |
| `topUpCode` | string | 下单购买时使用的加油包编码。 |
| `data` | long | 加油包流量数值。 |
| `dataUnit` | string | 流量单位。 |
| `currency` | string | 币种。 |
| `price` | decimal | 加油包价格。 |
| `retailPrice` | decimal | 加油包建议零售价。 |

## 3. 订单接口

Controller: `OrderOpenController`

### 3.1 查询订单

`POST /api/open/v1/order/search`

查询当前合作伙伴订单。

请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `page` | integer | 否 | 页码，默认 1。 |
| `limit` | integer | 否 | 每页条数，默认 10。 |
| `orderCode` | string | 否 | 订单编码精确过滤。 |
| `transactionId` | string | 否 | 客户交易 ID 精确过滤。 |
| `productType` | string | 否 | 产品类型过滤：`PACKAGE` 表示套餐订单，`TOP_UP` 表示加油包订单。 |

响应 `data.data[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderCode` | string | 订单编码。 |
| `transactionId` | string | 客户交易 ID。 |
| `productType` | string | 产品类型：`PACKAGE`、`TOP_UP`。 |
| `currency` | string | 币种。 |
| `quantity` | integer | 订单数量。 |
| `amount` | decimal | 订单金额。 |
| `status` | string | 订单状态：`PENDING`、`PROCESSING`、`DELIVERED`、`RETURNING`、`FAILED`、`REFUNDED`、`COMPLETED`。 |
| `createTime` | string | 创建时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `items[]` | array | 订单明细。 |

`items[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `packageCode` | string | 套餐编码。 |
| `packageName` | string | 套餐名称。 |
| `topUpCode` | string | 加油包编码；套餐订单为空。 |
| `units[]` | array | 订单单元。 |

`units[]` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderUnitCode` | string | 订单单元编码；购买加油包和退款时使用。 |
| `iccid` | string | ICCID。 |
| `quantity` | integer | 单元数量。 |
| `unitPrice` | decimal | 单价。 |
| `totalData` | decimal | 总流量。 |
| `totalUsedData` | decimal | 已用流量。 |
| `balanceData` | decimal | 剩余流量。 |
| `usageDataUnit` | string | `totalData`、`totalUsedData` 和 `balanceData` 使用的流量单位，例如 `MB`。 |
| `activeTime` | string | 激活时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `expireTime` | string | 过期时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `productStatus` | string | 产品状态：`INACTIVE`、`ACTIVE`。 |
| `status` | string | 订单单元状态：`PENDING`、`PROCESSING`、`DELIVERED`、`RETURNING`、`FAILED`、`REFUNDED`、`COMPLETED`。 |
| `deliveryTime` | string | 交付时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `receiveTime` | string | 接收时间，格式 `yyyy-MM-dd HH:mm:ss`。 |
| `refundTime` | string | 退款时间，格式 `yyyy-MM-dd HH:mm:ss`。 |

### 3.2 创建套餐订单

`POST /api/open/v1/order/package`

创建一个套餐订单。请求中可以包含多个套餐明细。

请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `transactionId` | string | 否 | 客户交易 ID；不传时系统自动生成。最长 128 个字符，只允许英文字母、数字和下划线，格式为 `^[A-Za-z0-9_]+$`。 |
| `amount` | decimal | 否 | 订单总金额，用于校验；不需要金额校验时可不传。 |
| `packageList` | array | 是 | 套餐订单单元列表，不能为空。 |

`packageList[]` 字段：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---:|---:|---|
| `packageCode` | string | 是 | - | 套餐编码。 |
| `iccid` | string | 否 | - | 已有 eSIM 的 ICCID；不传则系统分配新 eSIM。 |
| `quantity` | integer | 否 | 1 | 数量，必须大于等于 1。 |
| `price` | decimal | 否 | - | 单价，用于校验。 |

示例：

```json
{
  "transactionId": "TXN_001",
  "packageList": [
    {
      "packageCode": "PKG_001",
      "quantity": 1
    }
  ]
}
```

响应 `data` 为 `CreateOpenOrderResultVO`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `orderCode` | string | 创建后的订单编码。 |
| `transactionId` | string | 客户交易 ID。 |
| `items[]` | array | 结构同订单查询中的 item/unit。 |

### 3.3 创建加油包订单

`POST /api/open/v1/order/topup`

为已有订单单元购买加油包。

请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `topUpCode` | string | 是 | 来自 `/esim/topup/search` 的加油包编码。 |
| `orderUnitCode` | string | 是 | 已有套餐订单单元编码。 |
| `transactionId` | string | 否 | 客户交易 ID；不传时系统自动生成。最长 128 个字符，只允许英文字母、数字和下划线，格式为 `^[A-Za-z0-9_]+$`。 |
| `quantity` | integer | 是 | 数量，必须大于等于 1。 |
| `amount` | decimal | 否 | 总金额，用于校验。 |

响应 `data` 为 `CreateOpenOrderResultVO`，同 3.2。

### 3.4 退款订单单元

`POST /api/open/v1/order/refund`

退款/取消一个成功的订单单元。

请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `orderUnitCode` | string | 是 | 要退款的订单单元编码。 |

成功响应：

```json
{
  "code": "000000",
  "message": "ok",
  "data": null
}
```

## 4. 合作伙伴余额接口

Controller: `PartnerOpenController`

### 4.1 查询余额

`POST /api/open/v1/balance/query`

查询当前合作伙伴余额。无需请求体。

响应 `data` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `balance` | decimal | 合作伙伴账户余额。 |

响应示例：

```json
{
  "code": "000000",
  "message": "ok",
  "data": {
    "balance": 10000.000000
  }
}
```
