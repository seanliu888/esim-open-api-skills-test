# Open API 接口详细文档

> 所有接口路径前缀为 `/api/open/v1`，请求需携带认证签名头（见 `signature.md`）。
> 基础 URL 占位符：`{api_base_url}`（在 `SKILL.md` 顶部配置）

## 通用说明

### 请求格式
- Method: `POST`（所有接口均为 POST）
- Content-Type: `application/json`
- 认证头：`X-Access-Key` / `X-Timestamp` / `X-Nonce` / `X-Signature`

### 通用响应格式

```json
{
  "code": "000000",
  "message": "ok",
  "data": { ... }
}
```

`code` 为字符串类型，`"000000"` 表示成功，其他值表示失败，详见 `error-codes.md`。

### 通用分页请求字段

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `page` | int | 否 | 1 | 页码（从 1 开始） |
| `limit` | int | 否 | 10 | 每页条数 |

---

## 订购套餐完整流程

> **前置说明**：不需要先查余额，创建订单时系统自动扣款，余额不足会返回错误。

### 流程总览

```
① 查询套餐列表（选套餐）   → POST /package/search
        ↓ 拿到 packageCode
② 创建套餐订单              → POST /order/package
        ↓ 拿到 orderUnitCode、iccid、activationCode
③ [可选] 查询订单单元状态    → POST /order/search（用 orderCode 或 transactionId 查）
        ↓ 确认对应 orderUnitCode 的 status = SUCCESS
④ [条件：状态为 SUCCESS] 查询可用加油包 → POST /esim/topup/search（需要 iccid）
        ↓ 拿到 topUpCode
⑤ [条件：状态为 SUCCESS] 购买加油包       → POST /order/topup（需要 orderUnitCode + topUpCode）
⑥ 查询 eSIM 最新状态         → POST /esim/search（用 iccid 查）
⑦ [可选] 取消/退款           → POST /order/refund（需要 orderUnitCode）
```

### 各步骤说明

**① 查询套餐列表**
- 接口：`POST /api/open/v1/package/search`
- 目的：浏览可用套餐，选定后记录 `packageCode`
- 可按 `type`（COUNTRY/REGION/GLOBAL）或 `locationCode`（如 `CN`）过滤

**② 创建套餐订单**
- 接口：`POST /api/open/v1/order/package`
- 请求体关键字段：`packageList[].packageCode`（必填）
- `iccid`：**可选**。不传 → 系统分配新 eSIM；传入已有 ICCID → 套餐写入该 eSIM
- 响应中拿到：`orderUnitCode`（后续买加油包和退款要用）、`iccid`、`activationCode`（LPA 激活码）

**③ [可选] 确认订单单元状态**
- 接口：`POST /api/open/v1/order/search`
- 用 `orderCode` 或 `transactionId` 查订单，检查 `items[].units[].status`
- ⚠️ **只有 `status = SUCCESS` 时，才能发起加油包购买或退款**

**④ [条件] 查询可用加油包**
- 接口：`POST /api/open/v1/esim/topup/search`
- 前置条件：`orderUnitCode` 对应状态为 `SUCCESS`
- 请求体：`iccid`（必填，来自步骤②的响应）
- 响应拿到：`topUpCode`

**⑤ [条件] 购买加油包**
- 接口：`POST /api/open/v1/order/topup`
- 前置条件：`orderUnitCode` 对应状态为 `SUCCESS`
- 请求体必填：`topUpCode`（来自步骤④）、`orderUnitCode`（来自步骤②）、`quantity`（≥1）
- 系统自动扣款，成功后加油包生效

**⑥ 查询 eSIM 状态**
- 接口：`POST /api/open/v1/esim/search`
- 用 `iccid` 查询最新状态，获取 `activationCode`、`pin`、`puk`、`status`、`expiredTime` 等
- 将 `activationCode` 提供给终端用户，用于 eSIM 下载/安装

**⑦ [可选] 取消订单/退款**
- 接口：`POST /api/open/v1/order/refund`
- 前置条件：`orderUnitCode` 对应状态为 `SUCCESS`
- 请求体：`orderUnitCode`（必填）
- 退款成功后，对应 eSIM 套餐失效，余额返还

### 典型场景

**场景 A：新用户购买套餐（系统分配新 eSIM）**
```
① POST /package/search          → 选定 packageCode
② POST /order/package          → 不传 iccid，拿到 orderUnitCode + 新 iccid + activationCode
③ POST /order/search           → 确认 orderUnitCode status = SUCCESS
④ POST /esim/topup/search     → （可选）查可用加油包，拿到 topUpCode
⑤ POST /order/topup            → （可选）购买加油包
⑥ POST /esim/search            → 查 eSIM 状态，获取 activationCode 提供给用户
```

**场景 B：老用户给已有 eSIM 续订/加套餐**
```
① POST /package/search          → 选定 packageCode
② POST /order/package          → 传入已有 iccid
③ POST /order/search           → 确认 orderUnitCode status = SUCCESS
④ POST /esim/topup/search     → （可选）查可用加油包
⑤ POST /order/topup            → （可选）购买加油包
⑥ POST /esim/search            → 确认新套餐已生效
```

**场景 C：退款**
```
① POST /order/search            → 用 orderCode 查到 orderUnitCode
② 确认 orderUnitCode status = SUCCESS
③ POST /order/refund           → 传入 orderUnitCode，完成退款
```

---

## 1. 套餐接口

路径前缀：`/api/open/v1/package`

Controller: `PackageOpenController`

### 1.1 分页查询套餐

`POST /api/open/v1/package/search`

查询当前合作伙伴生效中的套餐列表。

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `page` | int | 否 | 页码，默认 1 |
| `limit` | int | 否 | 每页条数，默认 10 |
| `packageCode` | string | 否 | 套餐编码，模糊匹配 |
| `type` | string | 否 | 套餐类型：`COUNTRY` / `REGION` / `GLOBAL` |
| `locationCode` | string | 否 | 位置编码，用于匹配套餐覆盖范围，例：`CN` |

**响应 data：**

```json
{
  "page": 1,
  "limit": 10,
  "total": 100,
  "pages": 10,
  "data": [
    {
      "packageCode": "PKG_001",
      "packageName": "China 5GB 7 Days",
      "type": "COUNTRY",
      "supportTopUp": true,
      "data": 5,
      "dataUnit": "GB",
      "duration": 7,
      "durationUnit": "DAY",
      "currency": "USD",
      "price": 9.990000,
      "retailPrice": 19.990000,
      "locations": [
        {
          "iso2": "CN",
          "name": "China",
          "operators": [
            { "code": "CMCC", "name": "China Mobile", "mcc": "460", "mnc": "00" }
          ]
        }
      ],
      "topUps": [
        {
          "packageCode": "PKG_TOPUP_1GB",
          "topUpCode": "TOPUP_001",
          "data": 1,
          "dataUnit": "GB",
          "currency": "USD",
          "price": 2.990000
        }
      ]
    }
  ]
}
```

**响应字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `supportTopUp` | Boolean | 是否支持加油包：`true`/`false` |
| `data` | long | 流量数值 |
| `dataUnit` | string | 流量单位：`GB` / `MB` |
| `duration` | int | 有效期数值 |
| `durationUnit` | string | 有效期单位：`DAY` / `MONTH` |
| `price` | BigDecimal | 销售价格 |
| `retailPrice` | BigDecimal | 建议零售价 |
| `locations[].iso2` | string | 覆盖国家 ISO2 编码 |
| `locations[].name` | string | 覆盖国家名称 |
| `locations[].operators[].code` | string | 运营商编码 |
| `locations[].operators[].name` | string | 运营商名称 |
| `locations[].operators[].mcc` | string | MCC（移动国家代码） |
| `locations[].operators[].mnc` | string | MNC（移动网络代码） |
| `topUps[]` | array | 可用加油包列表（字段同 §2.2 OpenTopUpVO） |

---

## 2. eSIM 接口

路径前缀：`/api/open/v1/esim`

Controller: `EsimOpenController`

### 2.1 查询 eSIM

`POST /api/open/v1/esim/search`

分页查询当前合作伙伴的 eSIM 列表。

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `page` | int | 否 | 页码，默认 1 |
| `limit` | int | 否 | 每页条数，默认 10 |
| `iccid` | string | 否 | ICCID，精确匹配 |

**响应 data：**

```json
{
  "page": 1,
  "limit": 10,
  "total": 50,
  "pages": 5,
  "data": [
    {
      "iccid": "89012345678901234567",
      "msisdn": "8613812345678",
      "imsi": "460001234567890",
      "eid": "89012345...",
      "smdpStatus": "INSTALLED",
      "installCount": 1,
      "installDevice": "iPhone 14",
      "installTime": "2025-01-01 10:00:00",
      "activationCode": "LPA:1\$r.sp.example.com\$ACT-ABC...",
      "pin": "1234",
      "puk": "12345678",
      "activatedTime": "2025-01-01 10:05:00",
      "expiredTime": "2025-01-08 10:05:00",
      "status": "ACTIVATED",
      "packages": [
        {
          "orderUnitCode": "OUC_001",
          "packageCode": "PKG_001",
          "packageName": "China 5GB 7 Days",
          "data": 5,
          "dataUnit": "GB",
          "status": "ACTIVATED",
          "createTime": "2025-01-01 10:00:00"
        }
      ]
    }
  ]
}
```

### 2.2 查询可用加油包

`POST /api/open/v1/esim/topup/search`

根据 ICCID 查询当前套餐可购买的加油包。

**请求体：**

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|--------|--------|------|
| `iccid` | string | **是** | — | eSIM 的 ICCID |
| `page` | int | 否 | 1 | 页码 |
| `limit` | int | 否 | 10 | 每页条数 |

**响应 data：**

```json
{
  "page": 1,
  "limit": 10,
  "total": 3,
  "pages": 1,
  "data": [
    {
      "packageCode": "PKG_TOPUP_1GB",
      "topUpCode": "TOPUP_001",
      "data": 1,
      "dataUnit": "GB",
      "currency": "USD",
      "price": 2.990000
    }
  ]
}
```

---

## 3. 订单接口

路径前缀：`/api/open/v1/order`

Controller: `OrderOpenController`

### 3.1 查询订单

`POST /api/open/v1/order/search`

分页查询当前合作伙伴的订单列表。

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `page` | int | 否 | 页码，默认 1 |
| `limit` | int | 否 | 每页条数，默认 10 |
| `orderCode` | string | 否 | 订单编码，精确匹配 |
| `transactionId` | string | 否 | 客户交易 ID，精确匹配 |
| `productType` | string | 否 | 产品类型过滤 |

**响应 data：**

```json
{
  "page": 1,
  "limit": 10,
  "total": 20,
  "pages": 2,
  "data": [
    {
      "orderCode": "ORD_001",
      "transactionId": "TXN_001",
      "productType": "PACKAGE",
      "currency": "USD",
      "quantity": 1,
      "amount": 9.990000,
      "status": "SUCCESS",
      "createTime": "2025-01-01 10:00:00",
      "items": [
        {
          "packageCode": "PKG_001",
          "packageName": "China 5GB 7 Days",
          "topUpCode": null,
          "units": [
            {
              "orderUnitCode": "OUC_001",
              "iccid": "89012345678901234567",
              "quantity": 1,
              "unitPrice": 9.990000,
              "totalData": 5.000000,
              "totalUsedData": 0.000000,
              "balanceData": 5.000000,
              "status": "SUCCESS"
            }
          ]
        }
      ]
    }
  ]
}
```

### 3.2 创建套餐订单

`POST /api/open/v1/order/package`

创建套餐订单（可包含多个套餐，每个套餐可指定 ICCID 或购买数量）。

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `transactionId` | string | 否 | 客户交易 ID，未传时系统自动生成 |
| `amount` | BigDecimal | 否 | 订单总金额，用于校验系统计算金额 |
| `packageList` | array | **是** | 套餐订单单元列表，见下方 |

`packageList[]` 元素：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `packageCode` | string | **是** | 套餐编码 |
| `iccid` | string | 否 | 客户已有 eSIM 的 ICCID（有则写入该 eSIM） |
| `quantity` | int | 否 | 购买数量，默认 1 |
| `price` | BigDecimal | 否 | 单价，用于校验系统计算单价 |

**响应：**

```json
{
  "code": "000000",
  "message": "ok",
  "data": {
    "orderCode": "ORD_001",
    "transactionId": "TXN_001",
    "items": [
      {
        "packageCode": "PKG_001",
        "packageName": "China 5GB 7 Days",
        "topUpCode": null,
        "units": [
          {
            "orderUnitCode": "OUC_001",
            "iccid": "89012345678901234567",
            "quantity": 1,
            "unitPrice": 9.990000,
            "totalData": 5.000000,
            "totalUsedData": 0.000000,
            "balanceData": 5.000000,
            "status": "SUCCESS"
          }
        ]
      }
    ]
  }
}
```

### 3.3 购买加油包

`POST /api/open/v1/order/topup`

根据套餐订单单元编码（orderUnitCode）购买加油包。

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `topUpCode` | string | **是** | 加油包编码 |
| `orderUnitCode` | string | **是** | 所属套餐的订单单元编码 |
| `transactionId` | string | 否 | 客户交易 ID |
| `quantity` | int | **是** | 购买数量，≥ 1 |
| `amount` | BigDecimal | 否 | 总金额，用于校验 |

**响应：** 同「3.2 创建套餐订单」

### 3.4 取消订单

`POST /api/open/v1/order/refund`

根据订单单元编码取消已成功的订单（退款）。

**请求体：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `orderUnitCode` | string | **是** | 要取消的订单单元编码 |

**响应：** `OpenApiResponse<Void>`（成功时 data 为 null）

---

## 4. 余额接口

路径：`/api/open/v1/balance/query`（注意：不在 `/partner` 路径下）

Controller: `PartnerOpenController`

### 4.1 查询余额

`POST /api/open/v1/balance/query`

查询当前合作伙伴的账户余额。

**请求体：** 无（从认证 token 中解析 partnerId）

**响应：**

```json
{
  "code": "000000",
  "message": "ok",
  "data": {
    "balance": 10000.000000
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `balance` | BigDecimal | 账户余额 |
