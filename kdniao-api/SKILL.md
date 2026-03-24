---
name: "kdniao-api"
description: "封装快递鸟(api.kdniao.com)接口调用的核心逻辑和踩坑经验。当用户需要对接快递鸟接口（如取件码查询、运单订阅等）时调用。"
---

# 快递鸟 (KDNiao) API 对接与批量调用规范

本 Skill 提炼了对接快递鸟 `api.kdniao.com` 接口的核心经验，主要涵盖 RequestType 6019（运单订阅）、6020（取件码查询）、8001/8008（轨迹查询）、8003/8005（带坐标与地图轨迹的高级接口）以及 **1007（电子面单下单）**。在编写或维护快递鸟 API 调用代码时，请严格参考以下规范。

## 1. 核心业务防坑指南 (数据清洗)

**【极易错点 1】收件人手机号 (`ReceiverMobile`) 与虚拟号 (`VirtualNumber`) 的处理**
- **现象**：在实际业务中，很多收件人手机号带有分机号（例如 `17800655324-4729`）。
- **错误做法**：开发者常会根据号码中是否包含 `-`（横杠）来判断并把带有分机号的号码放入 `VirtualNumber` 字段。这会导致 API 返回 `无效的输入[缺少收件人手机号码【ReceiverMobile】]` 错误。
- **正确做法**：**无论手机号是否带有分机号，一律完整填入 `ReceiverMobile` 字段**。
- **概念修正**：`VirtualNumber` 字段实际上指的是**收件人的虚拟号码**（如隐私号），并非用于拆分真实手机号的分机号。

**【极易错点 2】轨迹查询 (8001/8003/8005/8008) 中的隐私号与 CustomerName 字段**
- **现象**：顺丰 (SF)、京东 (JD)、中通 (ZTO) 等部分快递在查询轨迹时有严格的隐私保护限制。
- **正确做法**：
  - **顺丰 (SF) / 中通 (ZTO) 等**：`CustomerName` 字段**必须**填入收件人或寄件人手机号的**后 4 位**（例如 `"CustomerName": "9213"`）。如果为空，接口会报错。
  - **京东 (JD) / 申通 (STO) 等常规快递及部分国际件**：`CustomerName` 可以留空 `""`。
  - **圆通 (YTO) 等（限 8001 等特定接口）**：若需在轨迹中同时获取取件码信息，可添加 `"IsNeedPickUpCode": true`，并通过 `"Receiver": {"Mobile": "完整手机号", "VirtualMobile": ""}` 对象传递手机号。

**【极易错点 3】1007 电子面单下单核心校验与约束**
- **OrderCode 唯一性**：`OrderCode`（订单号）必须全局唯一。使用相同的 `OrderCode` 重复请求，接口会返回相同的运单号；如果信息有修改需要重新生成运单，**必须**更换 `OrderCode`。
- **包裹数量与子母件 (Quantity)**：当 `Quantity > 1` 时，顺丰等快递会生成**子母件**，返回一个母运单号和多个子运单号。最多支持 50 个。
- **揽件通知机制 (IsNotice)**：
  - `IsNotice=0`（通知快递员上门），此时 `StartDate` 和 `EndDate`（上门时间范围）必须传值。
  - `IsNotice=1`（不通知/默认），如果是电商标快或填舱类产品，**必须**设为 `1`，否则接口直接报错。
- **运费支付与月结 (PayType & MonthCode)**：
  - `PayType=3`（月结）时，像顺丰这类快递**必须**提供 `MonthCode`（月结账号）。
- **增值服务 (AddService)**：保价 (`INSURE`)、代收货款 (`COD`) 等需放在 `AddService` 数组中。

## 2. 常用 RequestType 指令说明

- **1007 (电子面单下单)**：用于商户向快递公司下发实单并获取电子面单。
  - **核心必填项**：`ShipperCode`, `OrderCode`, `PayType`, `ExpType` (快递产品类型，如顺丰标快是2)，以及完整的 `Sender` 和 `Receiver` (必须包含省、市、区及详细地址)。
  - **动态参数**：可控制是否需要签回单 (`IsReturnSignBill`)、是否返回电子面单模板 (`IsReturnPrintTemplate`)、是否订阅轨迹推送 (`IsSubscribe`，建议开启以省去后续再调 6019 的麻烦)。
- **8001 (基础轨迹查询)**：用于主动查询运单的物流轨迹信息。
  - **请求入口**：统一使用 `https://api.kdniao.com/api/dist`。轨迹信息在 `Traces` 数组中返回。
- **8008 (轨迹高级订阅/查询)**：用于包含京东(JD)、顺丰(SF)、国际件(如 SUBIDA, XFEX 等)等场景的高级接口。
  - **特有现象**：
    - 在 8008 接口中，**顺丰同样需要提供手机后四位** (`CustomerName`)。
    - **支持主动传入 CallbackUrl**：通过在 `requestData` 中包含 `"CallbackUrl"` 字段（例如 `"CallbackUrl":"http://testpushclient.kdniao.cn:8889/express/kdniao/callback"`），可实现动态指定接收回调的地址。
- **8003 / 8005 (带地图坐标的轨迹查询/订阅)**：用于在获取轨迹的同时，返回网点或骑手的**经纬度坐标**以及**预计路线地图**。
  - **特有参数要求**：除了基础的 `ShipperCode` 和 `LogisticCode`，必须提供收发件人的省市信息（用于地图绘制和预计路线计算）：
    - `"Sender": {"ProvinceName": "省份", "CityName": "城市", "ExpAreaName": "区县"}`
    - `"Receiver": {"ProvinceName": "省份", "CityName": "城市", "ExpAreaName": "区县"}`
  - **坐标与地图开关**：
    - `"IsReturnCoordinates": 1`：开启返回轨迹节点的经纬度坐标。
    - `"IsReturnRouteMap": 1`：开启返回地图轨迹（通常为一张包含行动路线的图片链接或相关结构数据）。
- **6019 (取件码订阅)**：用于向快递鸟订阅某个运单，快递鸟后续会将取件码等状态推送到配置的回调地址。
  - **特有现象**：若接口返回 `业务错误[Subscribe repeat!]`，代表该运单此前已经成功订阅。这属于正常的业务拦截，并非代码签名或系统异常，统计时需单独处理。
  - **回调地址 (CallbackUrl)**：`https://api.kdniao.com/Ebusiness/EbusinessOrderHandle.aspx` 是快递鸟提供的标准回调处理地址示例（或需客户自行配置的接收地址），**它绝对不是请求的备用/回退入口**。
- **6020 (取件码查询)**：用于主动实时查询某个运单的取件码。
  - **特有现象**：即使该运单当前暂无取件码（例如还在路上），只要请求格式与签名正确，接口也会返回 `"Success": true`。此时返回的 `PickUpCode`, `PickUpAddress`, `PickUpStation` 字段将为空字符串 `""`。代码需要做好空字符串的兼容处理。

## 3. 接口签名算法 (DataSign)与安全规范

**【核心安全规范】**：调用本 Skill 生成代码时，**绝不能硬编码或泄露任何真实的 `EBusinessID` 和 `API Key`**。必须要求使用者（用户）自行提供，或者在生成的代码中使用占位符（如 `YOUR_API_KEY`）并提示用户替换。

快递鸟的 API 必须经过严格的签名校验，签名步骤如下：
1. 将**请求体的 JSON 字符串**与** API Key** 直接拼接（`requestData + key`）。
2. 将拼接后的字符串进行 **MD5** 加密。
3. 将 MD5 加密后的十六进制或字节结果进行 **Base64** 编码。
4. 将 Base64 字符串作为 `DataSign` 放入表单参数中，发送 HTTP POST 请求时确保被 **URL 编码**（`application/x-www-form-urlencoded`）。

**Python 签名实现示例**：
```python
import hashlib
import base64
import json

request_data = json.dumps(request_data_dict, separators=(',', ':'))
# 注意：请务必让使用者提供真实的 key，不要在代码仓库中泄露
key = "YOUR_API_KEY" 
# MD5 加密
md5_str = hashlib.md5((request_data + key).encode('utf-8')).hexdigest()
# Base64 编码
data_sign = base64.b64encode(md5_str.encode('utf-8')).decode('utf-8')
```

## 4. 请求体与表单构造

API 必须以 HTTP POST 发送，且 `Content-Type` 为 `application/x-www-form-urlencoded`，包含以下标准字段：

```python
import urllib.parse

post_data = {
    "RequestData": request_data, # 原始的 JSON 字符串
    "EBusinessID": "商户ID",
    "RequestType": "6020",       # 业务指令类型 (6019 或 6020)
    "DataSign": data_sign,       # 计算得出的签名
    "DataType": "2"              # 2 代表返回 JSON 格式
}
# 编码为 x-www-form-urlencoded 字节流
data = urllib.parse.urlencode(post_data).encode('utf-8')
```

## 5. 并发请求与批量处理

当需要一次性处理几百到上千条运单数据时，串行请求效率过低，**必须采用并发方案**：
- 推荐使用 `concurrent.futures.ThreadPoolExecutor`。
- 推荐线程池大小（`max_workers`）设置为 `10` 左右，以平衡本地性能和接口限流。
- **进度与状态反馈**：必须实现进度打印（如每处理 50 条打印一次进度），以便于观察。
