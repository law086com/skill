# 案件云 Open API 参考 (V2.0)

## 目录

- [认证与通用规范](#认证与通用规范)
- [Dashboard](#dashboard)
- [Cases 案件](#cases-案件)
- [Case Files 案件附件](#case-files-案件附件)
- [Calendar 日程](#calendar-日程)
- [Clients 客户](#clients-客户)
- [Records 记录](#records-记录)
- [Projects 项目](#projects-项目)
- [Finance 财务](#finance-财务)
- [Search & Enums 搜索与枚举](#search--enums-搜索与枚举)
- [Contracts 合同](#contracts-合同)
- [V1 兼容说明](#v1-兼容说明)
- [Scope 权限对照表](#scope-权限对照表)

---

## 认证与通用规范

### 请求认证

所有请求在 Header 中携带 PAT Token：

```
Authorization: Bearer {PAT_TOKEN}
```

Token 以 `law086_pat_` 开头，在 OA「个人设置 > AI管理」中生成。

### Base URL

从环境配置读取 `API_BASE_URL`，例如 `https://open.law086.com/api/v1`

### 响应格式

```json
{"code": 0, "msg": "", "data": {...}}
```

| code | 含义 | 处理方式 |
|------|------|----------|
| 0 | 成功 | 读取 data |
| 1 | 业务错误 | 展示 msg |
| 2 | 认证失败 | 提示重新生成 PAT |
| 3 | 权限不足 | 提示重新勾选 scope |

> **重要**: code 为**整数**，前端须用 `==` 宽松比较：`res.code == "0"`。禁止 `===` 严格比较。

### 请求编码

POST/PUT 请求体含中文时，须先写入临时文件再用 `curl -d @file` 发送（避免 Windows GBK 编码问题）。

```bash
echo '{"title":"开庭","htime":"2026-04-15 14:00:00"}' > /tmp/open_req.json
curl -s -X POST "{BASE}/calendar" -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" -d @/tmp/open_req.json
```

### 分页约定

分页接口返回标准 Laravel 分页结构：

| 字段 | 说明 |
|------|------|
| data | 数据列表 |
| current_page | 当前页码 |
| per_page | 每页条数 |
| total | 总条数 |
| last_page | 末页页码 |
| next_page_url | 下一页 URL（最后一页为 null） |

> **AI 使用约束（重要）**：以下列表端点为**分页接口**——`GET /cases`、`GET /clients`、`GET /projects`、`GET /calendar`、`GET /finance`、`GET /finance/expenses`、`GET /finance/distributions`、`GET /finance/fundflow`、`GET /cases/{code}/files`。律师与 AI 交互时永远只看几条数据，全量翻页毫无必要，请严格遵守：
>
> 1. **列表查询只取第一页**（page=1，默认 limit=20，财务新列表最大 100），靠 `keyword`/`g_status`/`type`/日期等筛选把范围缩到用户关心的几条。
> 2. **禁止为「列出全部」「统计总数」「逐条本地匹配」而翻完所有分页**——用户看不完，纯属浪费请求（某律师 1800+ 案件被翻 90+ 页就是典型反例）。
> 3. 用户想要更多 → 引导其补充筛选条件（关键词、状态、类型、时间），**不要翻页**。
> 4. 需要判断「命中几条」用响应里的 `total` 字段，财务汇总直接读响应里的 `sum` 字段（命中全量统计，非仅当前页），**不要靠翻页计数或手动累加**。
> 5. 统计数量（如「我有多少在办案件」）用 `GET /dashboard` 的聚合统计；统计财务全貌/排行/趋势直接用 `GET /finance/analytics`，不要全量拉取后本地 count。
>
> **注意区分「分页接口」与「全量接口」**：财务的 `GET /finance/receivables`、`GET /finance/receiverecord` 以及 `GET /contracts` 是**全量返回**（不分页，设计上一次性返回全部命中数据，靠参数筛选范围）。上述「禁止翻页」约束**只针对分页接口**，与这两个全量接口的设计不矛盾——全量接口本身就没有分页可翻。

### 数据可见范围

| 角色 | 可见范围 |
|------|---------|
| 个人空间本人 | 全部个人数据 |
| 团队/律所管理员或拥有者 | 本 org 下全部数据；其中团队拥有者/管理员可修改本 org 团队成员的日程 |
| 团队/律所普通成员 | 只能看自己参与的数据（RelatedWorker 过滤） |
| 律所拥有者（顶层律所 org + OWNER 角色，全所范围始终开启） | **读 + 写端点均跨子团队**：读端点（GET）全所可见；编辑端点（PATCH/PUT/上传）可操作全所任意记录（保留记录自身 org_id）；新建端点（POST /cases、/clients、/projects、/calendar、/contracts）支持可选请求参数 `org_id`（hashid）把记录归属到本所内任意子团队。 |

> **律所拥有者全所范围（Firm-Scope PAT，始终开启）**：
> - **读端点**：全所可见（顶层律所 + 所有直接子团队 org）。
> - **编辑端点**：owner 可跨子团队编辑/上传任意记录；编辑**不改归属**（保留记录自身 org_id），成员校验用记录自身 org。
> - **团队/律所管理员或拥有者**：本 org 下全部数据；其中团队拥有者/管理员可修改本 org 团队成员的日程（`PUT /calendar/{id}` 不限于本人主办/协办）。
> - **新建端点**：`POST /cases`、`POST /clients`、`POST /projects`、`POST /calendar`、`POST /contracts` 支持可选请求参数 `org_id`（hashid）。owner 可指定归属到本所内任意子团队，解码后校验 ∈ 全所集合，不在则报错 `"目标组织不在本所范围"`；未传默认 PAT 绑定 org。
> - **普通成员**（非管理员/拥有者、非律所顶层 owner）PAT 行为零变化：读只看本 org/自己参与；写端点传非自身 org 会报错 `"目标组织不在本所范围"`。
> - owner 角色被撤销后最多 60s 内（子树 Redis 缓存 TTL）收缩为单 org。
> - 组织结构目前仅支持扁平一层（顶层律所 + 直接子团队）；多级团队（律所→部门→小组）递归展开为二期，不在本期支持范围。
> - 跨子团队 host/assit 改派未开放（update 不暴露 host/assit 字段）。

---

## Dashboard

### GET /dashboard - 每日概览

Scope: `dashboard.read`

返回当前用户当日的待办事项、日程、案件统计等摘要信息。

**参数**: 无

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| todo_count | int | 待办事项数 |
| today_records | array | 今日日程列表 |
| case_stats | object | 案件统计（在办/结案/归档数量） |
| unread_count | int | 未读消息数 |

> 注: 具体字段以实际返回为准，该端点为汇总视图。

---

## Cases 案件

### GET /cases - 案件列表

Scope: `cases.read`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | string | 否 | 按案件名称或案件编号（`c_num`）模糊搜索 |
| g_status | int | 否 | 案件状态: 1=在办, 2=结案, 3=归档 |
| type | int | 否 | 案件类型: 1=民事, 2=商事, 3=仲裁, 4=刑事, 5=行政 |
| page | int | 否 | 页码，默认 1 |
| limit | int | 否 | 每页条数，默认 50 |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 案件 ID（hashid） |
| case_name | string | 案件名称 |
| case_code | string | 案件唯一标识（路径参数 `{code}`，系统自动生成，不可修改） |
| c_num | string | **案件编号**（OA 界面「案件编号」列，支持创建时自定义与 PATCH 修改） |
| anhao | string | **案号**。有审理程序行时取程序行的 `anhao`（多个程序用中文逗号「，」连接），**没有程序行时才回落主表遗留列**。与 OA「案号」列同源 |
| g_status | int | 状态 (1=在办, 2=结案, 3=归档)，由 `j_time`/`g_time` 推导 |
| g_status_text | string | 状态文本（在办/结案/归档） |
| type | int | 类型 (1=民事, 2=商事, 3=仲裁, 4=刑事, 5=行政) |
| type_text | string | 类型文本 |
| process_code | string | 审理程序代码（有程序行时取 id 最小的一条；多程序全量见 `GET /cases/{code}` 的 `processes[]`）。枚举见 `GET /enums` |
| process_text | string | 审理程序名（**对外枚举口径**，如 `初审一审`；与 `processes[].process_text` 同源）。口径见下方「案件程序 / 案号 的两套存储」 |
| degree | int | 等级 (0=次要, 1=一般, 2=重要) |
| org_id | int | 组织 ID |
| pr_time | string | **委托时间**（OA/APP 界面「委案日期」，业务上也叫接案/立案日期），`Y-m-d H:i:s` |
| j_time | string/null | 结案时间（未结案为 `null`） |
| g_time | string/null | 归档时间（未归档为 `null`） |
| created_at | string | 创建时间 |
| host_text | string | **主办律师**姓名（`sr_related_worker` 的 host 角色，**不是法官**） |
| host_uid | string | 主办律师 uid（hashid） |
| c_name | string | 第一委托方名称 |
| cb_name | string | **承办人员（法官）文本**：单个显示 `姓名` 或 `姓名-电话`；该案有多个审理程序时按程序分组并加 `程序名:` 前缀（如 `初审一审:张三-13800138000，二审:李四`）；无则空串 `""`。与 OA 案件列表「承办人员」列同口径 |
| org_name | string | **仅顶层律所 owner（全所范围）返回**，案件所属团队名（来自 `Org.name`）。普通成员/子团队管理员的响应不包含此字段 |
| custom_fields | array | 案件自定义字段（定义+当前值自描述数组，结构同 GET /cases/{code} 的 `custom_fields`，每项含 `key/name/type/value/options/required`）。未配置字段定义时为 `[]` |
| custom_tag | array | 案件资源级分类标签（字符串数组，无标签时 `[]`） |

> **AI 使用建议**：本端点是**分页接口**。只取第一页（page=1，limit 默认 50），用 `keyword`/`g_status`/`type` 把结果缩到几条。**禁止为「列出全部案件」「统计总数」而翻完所有分页**——用户看不完。判断命中数用响应 `total`；统计数量用 `GET /dashboard`。详见「认证与通用规范 > 分页约定」。
>
> **「法官」看 `cb_name`，不要看 `host_text`**：列表里 `host_text` 是**主办律师**（我方办案人员），`cb_name` 才是**法官/承办人员**（法院一方）。两者是完全不同的概念，勿混用（详见 PATCH /cases 的「承办人员（法官）≠ 主办律师」说明）。

> **⚠️ 案件程序 / 案号 的两套存储（读写不同源就会「数据在库但 OA 看不到」）**
>
> | 界面上的列 | **权威来源**（OA 列表/详情/文书模板只读这里） | 历史遗留列（主表；`process_code` 的 migration 注释原文就是「案件程序code--废弃」） |
> |---|---|---|
> | 案件程序 | `sr_related_process.process_text`（审理**程序行**） | `sr_lawcase.process_code` |
> | 案号 | `sr_related_process.anhao`（**程序行的**案号） | `sr_lawcase.anhao` |
>
> - OA 的 `Lawcase::dealBind`（列表）与 `Lawcase::getInfoById`（详情）都会用程序行派生值**无条件覆盖**主表值 —— 所以案件**若没有程序行，OA 这两列永远是空白**，而主表/Open API 里却查得到，极易被误判成「列没勾选」「看错页面」。
> - 因此 Open API 侧：`POST /cases` 传了 `process_code`/`anhao`、或 `PATCH /cases/{code}` 传了 `process_code`/`anhao`/`unit_name`+`unit_type`，**都会同步写好程序行**（同时保留主表双写，兼容既有回读）。
> - 回读（列表 + 详情顶层 + `processes[]`）**以程序行为准**，只有**该案件完全没有程序行**时才回落主表遗留列。
> - `process_text` 有两套口径，别混：**落库 / OA 显示**用入库真值（`101 → 一审`，`ProcessService::getProcessCodeMap()`）；**Open API 回读**用对外枚举（`101 → 初审一审`，`Lawcase::$process_arr`）。
> - **排查口诀**：`GET /cases` 里看得到案号、用户在 OA 里看不到 → 十有八九是这条案件**没有程序行**（历史数据，或更早期 Open API 建的案件）。用 `GET /cases/{code}` 看 `processes` 是否为空即可确认。
> - **AI 侧补救办法**：对这类案件重新 `PATCH /cases/{code}`，带上 `process_code` 与 `anhao`，即会自动补出程序行，OA 立刻可见。例：`PATCH /cases/ABC123 '{"process_code":101,"anhao":"(2026)鄂11民初12号"}'`。

### GET /cases/{code} - 案件详情

Scope: `cases.read`

返回完整案件信息，包含当事人、阶段、受理单位等。路径参数使用 `case_code`（非 id）。

**参数**: 路径参数 `code` = `case_code`（必填）

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 案件 ID（hashid） |
| case_name | string | 案件名称 |
| case_code | string | 案件唯一标识（路径参数 `{code}`，系统自动生成，不可修改） |
| c_num | string | **案件编号**（OA 界面「案件编号」列，支持创建时自定义与 PATCH 修改） |
| type | int | 案件类型 |
| g_status | int | 案件状态 |
| anyou | string | 案由 |
| stage_text | string | 当前阶段 |
| pr_time | string | **委托时间**（OA/APP 界面「委案日期」，业务上也叫接案/立案日期），`Y-m-d H:i:s`。可经 `PATCH /cases/{code}` 的 `pr_time` 修改，回读值可原样回写 |
| j_time | string | 结案日期 |
| g_time | string | 归档日期 |
| c_amount | decimal | 标的额 |
| w_fee | decimal | 代理费 |
| charge_desc | string | 收费说明 |
| fee_mark | string | 收费备注（≤256 字） |
| fee_subject | string | 收费标的物（≤32 字） |
| charges | array | **收费方式明细**（每案每收费方式一行，见下方结构说明；无则 `[]`） |
| case_mark | string | 案件备注 |
| unit_name | string | 受理单位名称 |
| unit_type | int | 受理单位类型 (1=法院, 2=检察院, 3=公安机关, 4=仲裁机构, 5=调解机构, 6=鉴定机构, 7=行政机构) |
| org_id | int | 组织 ID |
| degree | int | 等级 |
| fee_type | int | 收费类型 (1=定额, 2=风险, 3=计时, 4=计件, 5=免费) |
| process | string | 案件程序（有程序行时取 `processes[].process_text` 的第一条） |
| anhao | string | **案号**（有程序行时取各程序行 `anhao` 用中文逗号「，」连接；没有程序行才回落主表遗留列）。逐程序的案号见 `processes[].anhao` |
| parties | array | 当事人列表（历史上写作 privyc，实际字段名为 **parties**） |

**`charges` 数组元素结构**（收费方式明细，`fee_type` 字段为旧冗余、以本数组为准）:

| 字段 | 类型 | 说明 |
|------|------|------|
| charge_type / charge_type_text | int/string | 收费方式: 1定额收费 / 2风险代理 / 3计时收费 / 4计件收费 / 5免费 |
| pay_type / pay_type_text | int/string/null | 支付方式: 1一次性支付 / 2分期支付 / 3全风险 / 4半风险 / 5不同费率 / 6单一费率 / 7不同单价 / 8同一单价；免费或未选类别时为 null |
| risk_rate_type | int/null | 风险费率基准（仅风险代理）: 1按标的额 / 2按执行回款 / 3按减损额 |
| rate | decimal/null | 费率/比例（风险、计时-单一费率） |
| contract_amount | decimal/null | 委托合同金额（定额） |
| fixed_amount | decimal/null | 固定收费金额（风险-半风险、计时、计件） |
| unit_price | decimal/null | 单价（计件-同一单价） |
| yg_zx_amount / yg_js_amount | decimal/null | 预估执行回款 / 预估减损额（风险，按 risk_rate_type） |
| parties[].id | string | 当事人 ID（hashid）。PATCH 修改/删除当事人时回传此值 |
| parties[].name | string | 名称 |
| parties[].type | int | **是否我方委托方**：1=委托方（我方代理），2=对方当事人（与诉讼地位 `c_type` 相互独立，允许被告为 1、原告为 2） |
| parties[].c_type | int | 诉讼地位/属性代码（见 POST /cases 的 c_type 枚举表；0=未设置） |
| parties[].c_type_text | string | 诉讼地位/属性中文名（如"原告"、"被告"、"上诉人"；未设置为空串） |
| parties[].dsr_type | int | 1=个人, 2=单位 |
| parties[].link_type / link_type_text | int/string | 同 type / 「委托方」「对方」 |
| parties[].card_num | string | 证件号码 |
| parties[].phone | string | 联系电话 |
| parties[].address | string | 地址 |
| cl_id | string | 关联客户 ID（hashid，可为 null） |
| link_pr | string | 关联项目 ID（hashid，可为 null） |
| created_at | string | 创建时间 |
| updated_at | string | 更新时间 |
| org_name | string | **仅顶层律所 owner（全所范围）返回**，案件所属团队名（来自 `Org.name`）。普通成员/子团队管理员的响应不包含此字段 |
| custom_fields | array | 案件自定义字段当前值（定义+值自描述数组，见下方结构说明）。未配置字段定义时为 `[]` |
| custom_tag | array | 案件资源级分类标签（字符串数组，无标签时 `[]`） |
| processes | array | 案件的**审理程序**列表（每程序各带法官与开庭日期），见下方结构说明。无程序时为 `[]` |

**`processes` 数组元素结构**（一个案件可有多个程序，如一审/二审/再审）：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 程序 ID（hashid）。写入法官信息（`judge_data`）与录传票（`related_process_id`）时都回传此值 |
| process_code | int | 程序代码 |
| process_text | string | 程序名（对外枚举口径，与顶层 `process` 同源） |
| unit_name | string | 该程序的受理单位名称 |
| unit_type | int | 该程序受理单位类型（枚举同顶层 `unit_type`） |
| unit_type_text | string | 受理单位类型文本 |
| has_trial_time | int | 该（案件类型, 程序）是否为**开庭类**程序: 1=是, 0=否（按 bool 理解）。**只有 1 才能录传票** |
| trial_time | string | 该程序现有**开庭日期**（`Y-m-d H:i`）；无则为空串 `""` |
| anhao | string | **该程序行的案号**（OA「案号」列读的就是这里）。多程序案件（一审/二审各有案号）按程序区分；写入用 `PATCH /cases/{code}` 的 `related_process_id` + `anhao` |
| judges | array | 该程序的法官/承办人列表，元素 `{ id(hashid), name, phone, job }`；无则 `[]`。写入/修改走 `PATCH /cases/{code}` 的 `judge_data`（回传 `id` 可精确改删）；列表页对应字段是 `cb_name` |

> 顶层 `court` 字段（含 `court.judge` 姓名字符串）为兼容旧调用方保留，只取最新一条程序；多程序案件请用 `processes[]`。
>
> **查询「法官/承办人员」的推荐姿势**：列表用 `GET /cases` 的 `cb_name`（与 OA 列表同口径）；要改就用 `GET /cases/{code}` 取 `processes[].id` + `judges[].id`，再 `PATCH /cases/{code}` 传 `judge_data`。**不要去看 `host`/`host_text`** —— 那是主办律师（我方办案人员），不是法官。

**`custom_fields` 数组元素结构**（与 `GET /cases/create-form` 的 `dynamic_fields` 同源，另附当前值）:

| 字段 | 类型 | 说明 |
|------|------|------|
| key | string | 字段键，形如 `cusfields_id_{hashid}`（回写时原样使用，见 PATCH /cases 的 `custom_fields` 参数） |
| name / description | string | 字段中文名 |
| type | string | 字段类型小写: text / datetime / select / multi_select / textarea / image |
| required | bool | 是否必填 |
| options | array | 选项列表 `[{value,label}]`（仅 select / multi_select 且配置了选项时返回） |
| value | string | 当前值（恒为字符串，空值 `""`；multi_select 为逗号拼接串如 `"一审,二审"`） |

### GET /cases/create-form - 获取案件自定义字段表单 schema

Scope: `cases.write`

返回案件**自定义字段**定义（含字段键、类型、选项、必填、分类标签候选）。案件基础信息仍走 `GET /enums` + 直接 `POST /cases`（不走 create-form 两步流程）；仅当用户要读写**自定义字段**时才需要先调本端点。

**参数**: 无

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| form_schema | object | 表单 schema 定义 |
| form_schema.sections | array | 表单分区列表（1 个分区：custom 自定义信息） |

**sections 分区结构**:

1. **custom** - 自定义信息
   - custom_tag (multi_select): 分类标签，options 由字段级标签汇总生成
   - dynamic_fields: 案件自定义字段定义（动态生成），每项含:
     - key: `cusfields_id_{hashid}`（提交时作为 `custom_fields` 的键原样回传，也接受去掉前缀的裸 hashid）
     - type: text / datetime / select / multi_select / textarea / image（小写）
     - name / description: 字段中文名
     - required: 是否必填（创建时必填字段必须提供且非空）
     - options: `[{value,label}]`，仅 select / multi_select 且配置了选项时返回；**值必须从选项中取**

```json
{
  "code": 0,
  "data": {
    "form_schema": {
      "sections": [
        {
          "name": "custom",
          "title": "自定义信息",
          "fields": [
            {"key": "custom_tag", "type": "multi_select", "description": "分类标签", "required": false, "options": [{"value": "重点", "label": "重点"}]}
          ],
          "dynamic_fields": [
            {"key": "cusfields_id_J3GGbB3j", "type": "select", "description": "争议类型", "name": "争议类型", "required": true, "options": [{"value": "一审", "label": "一审"}, {"value": "二审", "label": "二审"}]}
          ]
        }
      ]
    }
  }
}
```

> 个人空间 PAT 只返回本人字段定义；组织空间返回本组织（或案件所属组织）的定义。

### PATCH /cases/{code} - 更新案件

Scope: `cases.write` | **高危操作，需二次确认**

V2 将 V1 的 PUT 改为 PATCH，路径参数使用 `case_code`（明文字符串，非数字 id 也非 hashid）。

> **律所拥有者可跨子团队编辑**：owner 的 PAT 可 PATCH 全所（顶层律所 + 直接子团队 org）任意案件；编辑不改归属（保留案件自身 org_id）。非 owner 只能编辑本 org 且自己参与的案件。

**参数**（仅以下字段可更新，传入其它字段会被静默忽略）:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| c_num | string | 否 | **案件编号**（OA 界面「案件编号」列，最大 128 字）。未传 = 保持原值；**不允许传空**（显式传 `null`/空串/纯空白报 `案件编号不能为空`；非标量报 `案件编号格式无效`；超长报 `案件编号长度不能超过128字`）。校验先于事务，失败整单零写入 |
| process_code | int | 否 | 审理程序代码（只允许 GET /enums 返回的合法值） |
| case_mark | string | 否 | 案件备注（允许清空） |
| anhao | string | 否 | 案号（最大 128 字）。**同时写入审理程序行**（OA「案号」列读的是程序行，见上方「案件程序 / 案号 的两套存储」）；多程序案件请配合 `related_process_id`，否则报错 |
| degree | int | 否 | 等级: 0=次要, 1=一般, 2=重要（只允许这三个值） |
| charge_desc | string | 否 | 收费描述（最大 100 字，允许清空） |
| c_amount | number | 否 | 标的额（数字，≥0） |
| w_fee | number | 否 | 代理费（数字，≥0） |
| fee_mark | string | 否 | 收费备注（最大 256 字） |
| fee_subject | string | 否 | 收费标的物（最大 32 字） |
| current_stage_id | string | 否 | 当前阶段 ID（hashid 编码，必须属于当前案件，切换该阶段为当前活跃阶段） |
| anyou | string | 否 | 案由（最大 64 字） |
| related_process_id | string | 否 | **审理程序 ID**（hashid，来自 `GET /cases/{code}` 的 `processes[].id`）。用于多程序案件指定「`anhao` / `unit_name`+`unit_type` 改的是哪一条程序行」。必须属于当前案件。省略时的定位规则见下方「审理程序定位」 |
| unit_name | string | 否 | 受理单位名称（最大 128 字）⚠️ **必须与 `unit_type` 同时提供**；写入审理程序行 |
| unit_type | int | 否 | 受理单位类型: 1=法院, 2=检察院, 3=公安机关, 4=仲裁机构, 5=调解机构, 6=鉴定机构, 7=行政机构 ⚠️ **必须与 `unit_name` 同时提供**；写入审理程序行 |
| stage_text | string | 否 | 阶段文本（不可传空值，新增或激活该阶段为当前阶段） |
| pr_time | string | 否 | **委托时间（接案/委案日期）**，`YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM:SS`。未传 = 保持原值；**不允许传空**（空值/非法格式整单失败，见下方「委托时间（pr_time）」） |
| judge_data | string/object | 否 | **法官（承办人员）写入**（契约同 POST /cases，见下方「法官/承办人员（judge_data）」）：replace 全量替换 / add 新增或改属性 / delete 删除 |
| custom_fields | string/object | 否 | 自定义字段值 JSON（见下方说明；键支持 `cusfields_id_{hashid}`（create-form 原样回传）或裸 `{hashid}`，两种形态等价） |
| custom_tag | string/array | 否 | 案件分类标签。数组自动拼接为逗号串；传空串 `""` 显式清空；未传不动 |
| privyc_data | string/object | 否 | **当事人更新**（JSON 字符串或对象，见下方「privyc_data 更新说明」）：replace 全量替换 / add 追加或改属性 / delete 删除 |
| charge_data | string/array | 否 | **收费方式更新**（契约同 POST /cases 的「收费方式（charge_data）说明」，**全量替换**：未包含的收费方式行被删除，`[]` = 清空） |

> ⚠️ 注意：POST 的 `privyc_data` 是**纯数组**（初始当事人集合）；PATCH 的 `privyc_data` 是**带 action 的对象**（更新指令）——两者同名不同形态。`judge_data` 在 POST 与 PATCH **是同一份契约**（都是带 action 的对象），没有这个差异。

**审理程序定位（`related_process_id` / `process_code`）**：

`anhao`、`unit_name`+`unit_type` 都挂在**某一条审理程序**上，PATCH 时按以下优先级定位目标程序行：

| 优先级 | 条件 | 目标程序行 |
|---|---|---|
| 1 | 传了 `related_process_id` | 该 id 对应的程序行（必须属于当前案件，否则报错；hashid 无法解析 → `审理程序 id 无效`） |
| 2 | 传了 `process_code` | 按 `(案件, process_code)` 定位；**不存在则新建**该程序行 |
| 3 | 案件只有 1 条程序行 | 用它 |
| 4 | 案件**没有**程序行 | 用主表遗留 `process_code` 兜底（空则「其它」）**新建**程序行 |
| 5 | 案件有 **≥2** 条程序行且都没传 | ❌ 报错 `该案件有多个审理程序，请用 related_process_id 指定要更新哪一个（可先调 GET /cases/{code} 取 processes[].id）` |

- **只传 `process_code`（不传 anhao/unit）也会建出程序行** —— 这正是批量导入场景让 OA「案件程序」列有值的办法。
- 多程序案件改案号示例：

```bash
# 1. 看有哪些程序、各自的 id 与案号
GET /cases/ABC123         # → data.processes[]: [{id, process_code, process_text, anhao, judges…}]
# 2. 只改「二审」那条的案号（禁止不带 related_process_id 硬改，接口会拒绝）
PATCH /cases/ABC123 '{"related_process_id":"<二审的 processes[].id>","anhao":"(2026)鄂11民终456号"}'
```

- 校验**先于事务**：定位失败时，同请求的其它字段零变化。

**委托时间（pr_time）**：

| 传值 | 行为 |
|------|------|
| 不传 | 保持原值不动（**两态参数**，不是 close/archive 那类三态参数） |
| `2026-01-05` | 写入（dateTime 列落 `2026-01-05 00:00:00`）。OA/APP 日期选择器的提交口径 |
| `2026-01-06 08:30:00` | 写入。`GET /cases/{code}` 的回读口径，可原样回写 |
| `""` / 纯空白 / `null` | ❌ `委托时间不能为空` |
| `2026/01/05`、`2026-1-5`、`2026-13-45`、`2026-02-30`、`2026-01-05 25:00:00`、数组 | ❌ `委托时间格式错误，应为 YYYY-MM-DD` |

> **为什么不允许清空**：`sr_lawcase.pr_time` 是列表「办理天数」与案件统计的计算基准，写 `NULL` 会让按天计算产出荒谬值；建案时（`POST /cases`）该列也必有值（不传兜底当天）。校验**先于事务**，失败时同请求的其它字段零变化。
> **与 POST 的差异**：`POST /cases` 对 `pr_time` 是「不传/传空 → 当天」的兜底口径（建案必须有值）；PATCH 侧不允许空值。要清空请到 OA 网页端操作。


> ⚠️ 注意：POST 的 `privyc_data` 是**纯数组**（初始当事人集合）；PATCH 的 `privyc_data` 是**带 action 的对象**（更新指令）——两者同名不同形态。

**`privyc_data` 更新说明**（仅 PATCH /cases/{code}）:

```json
{ "action": "replace", "privyc": [ { "name": "李凯达", "c_type": "上诉人" }, { "name": "展创未来", "c_type": "被上诉人" } ] }
```

| action | 语义 | 要点 |
|--------|------|------|
| replace | 软删该案**全部**现有当事人，插入 `privyc` 数组作为新集合 | **全量修正当事人的首选**；元素校验同 POST（显式 `type` 与 `c_type` 互不覆盖，未传 `type` 时才按 `c_type` 缺省推导）；**空数组被拒绝**（案件必须至少一名当事人） |
| add | 逐条追加；**同名（trim 后全等）的当事人原地更新**，只覆盖显式提供的字段 | 给单个当事人改诉讼地位或改委托方归属用它：只传 `name` + `c_type` 时不动原 `type`；只传 `name` + `type` 时不动原 `c_type`；防重复录入 |
| delete | 按 `id`（hashid，来自 `GET /cases/{code}` 的 `parties[].id`）删除 | 删除后案内须仍至少一名当事人，否则整单失败；id 不属于该案 → `当事人不存在或不属于该案件` |

- 报错：action 缺失/非法 → `请指定操作类型 action：replace(替换) / add(追加) / delete(删除)`；c_type 非法 → `委托方属性无效：{原值}…`（文案同 POST）。
- **改当事人不会重建案件名**（案件名是独立可编辑字段）；主表 `privyc_type`（代理进攻方/防御方）会自动随 `type=1` 委托方的 `c_type` 同步更新。
- 失败整单回滚：任一环节出错，案件主表与本批当事人都不变。

**修正示例**：

```bash
# 1. 看当前当事人
GET /cases/{code}          # → data.parties[]
# 2. 全量替换为正确身份（李凯达=上诉人委托方、展创未来=被上诉人对方）
PATCH /cases/{code} '{"privyc_data":{"action":"replace","privyc":[{"name":"李凯达","type":1,"c_type":"上诉人"},{"name":"展创未来","type":2,"c_type":"被上诉人"}]}}'
# 3. 仅修正「我方代理关系」（把被告俞越改为委托方 type=1，把原告稀庆峰改为对方 type=2，保留双方原有 c_type）
PATCH /cases/{code} '{"privyc_data":{"action":"add","privyc":[{"name":"俞越","type":1},{"name":"稀庆峰","type":2}]}}'
```

**`custom_fields` 写入说明**（POST /cases 与 PATCH /cases/{code} 共用同一契约）:

**`charge_data` 收费方式说明**（POST /cases 与 PATCH /cases/{code} 共用同一契约）:

- 形态：JSON 字符串或数组，每元素 = 一种收费方式。**全量替换**——本次未包含的收费方式行会被删除；传 `[]` = 清空全部收费方式。
- **联动矩阵**（pay_type 与金额字段按 charge_type 收口，矩阵外金额字段被忽略）：

| charge_type | pay_type（可选） | 接受的金额字段 |
|---|---|---|
| 1 定额收费 | 1一次性支付 / 2分期支付 | contract_amount 委托合同金额 |
| 2 风险代理 | 3全风险 / 4半风险 | rate + risk_rate_type(1按标的额/2按执行回款/3按减损额)；risk_rate_type=2→yg_zx_amount；=3→yg_js_amount；pay_type=4→fixed_amount |
| 3 计时收费 | 5不同费率 / 6单一费率 | pay_type=6→rate；fixed_amount |
| 4 计件收费 | 7不同单价 / 8同一单价 | pay_type=8→unit_price；fixed_amount |
| 5 免费 | （不传） | （不传） |

- 校验：同批 charge_type 不得重复；金额须 ≥0；`charge_data` 为空数组是**显式清空**（与"不传"不同）；失败整单拒绝零写入（与主表/法官/当事人/自定义字段同事务回滚）。
- **pay_type 可选**（对齐 OA 手工建案/Excel 导入：只选收费方式、类别金额留空）：未提供 → 该行仅落 charge_type 与非门控金额字段（定额 `contract_amount`、风险 `rate`+`risk_rate_type` 及预估额、计时/计件 `fixed_amount` 仍可提供）；pay 门控字段（风险 `fixed_amount`、计时 `rate`、计件 `unit_price`）被静默忽略。**用户没给的收费类别/金额不要编造**——留空即可，用户可在 OA 网页端补选。行内全量替换：同类型重提交不带 `pay_type` 会把旧类别清回未定（`risk_rate_type` 同理）。
- **主表冗余字段（c_amount/w_fee/charge_desc/fee_mark/fee_subject）走独立参数**，不随 charge_data 双写。

**示例**：

```bash
# 风险代理（半风险）：费率 8% 按标的额 + 基础费 1 万
POST /cases '{"type":1,"privyc_data":"…","charge_data":[{"charge_type":2,"pay_type":4,"rate":8,"risk_rate_type":1,"fixed_amount":10000}]}'
# 定额 + 计件组合；之后改为只留计件（定额行被删）
PATCH /cases/{code} '{"charge_data":[{"charge_type":4,"pay_type":8,"unit_price":2000,"fixed_amount":5000}]}'
```

- 形态：推荐 JSON 字符串（如 `"{\"cusfields_id_J3GGbB3j\":\"一审\"}"`），也接受 JSON 对象。
- 键：从 `GET /cases/create-form` 的 `dynamic_fields[].key` 原样回传；去掉 `cusfields_id_` 前缀的裸 hashid 也接受。
- 值：恒为字符串/数字。`multi_select` 为逗号拼接串（如 `"一审,二审"`，不是数组）；`datetime` 为 `YYYY-MM-DD`；`select`/`multi_select` 的值必须来自 schema 的 `options`。
- 部分更新：只改传入的键，未传字段保持原值；非必填字段可传空串 `""` 清空。
- 校验：字段 id 不存在 → `"自定义字段id不存在"`；选项外取值 / 必填传空 / 日期格式错误 → 中文可读报错，整单失败不落库。

**法官/承办人员（`judge_data`）写入说明**（POST /cases 与 PATCH /cases/{code} **共用同一份契约**）:

> **术语口径（重要，别找错字段）**：`sr_judge` 表在 Open API 输出里叫**法官**，在 OA 界面标签叫**承办人员**，是**同一张表**；OA 案件列表的「承办人员」列就是本接口响应里的 `cb_name`。它与**主办律师**（`host` / 列表 `host_text`，即我方办案人员）是两个完全不同的概念 —— 找「法官」不要去看 `host`/`host_text`。

```json
{ "process_code": 101, "action": "replace",
  "judges": [{ "id": "abc123", "name": "张三", "phone": "13800138000", "job": "审判长" }] }
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| process_code | int | 是 | 案件程序代码（∈ `GET /enums` 的 `process_code` 枚举）。该程序不存在时按 `(case_id, process_code)` **自动创建**审理程序 |
| action | string | 是 | `replace` 替换 / `add` 新增或改属性 / `delete` 删除。**API 不做任何猜测，必须显式指定** |
| judges | array | 是 | 法官列表，单次最多 50 条 |
| judges[].id | string | `delete` 时必填 | 法官 ID（hashid，来自 `GET /cases/{code}` 的 `processes[].judges[].id`） |
| judges[].name | string | `replace`/`add` 时必填 | 法官姓名（≤128 字，trim 后不可为空） |
| judges[].phone | string | 否 | 联系电话（≤128 字） |
| judges[].job | string | 否 | 职务（≤128 字，如「审判长」） |

| action | `judges` 语义 | 行为 |
|--------|--------------|------|
| `replace` | 目标程序的**全量**法官列表 | 软删该程序下**全部**法官后插入；**传空数组 `[]` = 清空该程序全部法官** |
| `add` | 待新增/更新项 | 按 `name` 在**该程序内** upsert：同名 → **仅覆盖显式提供的 `phone`/`job`**，新名 → 插入。防重复录入 |
| `delete` | 待删除项 | 按 `id`（hashid）软删；id 缺失/解码失败/不属于该程序 → 报错，**不静默跳过** |

- **`add` 的「未提供 vs 显式空串」**：`phone`/`job` 未提供 = 保持原值；显式传空串 `""` = 清空。只改电话（不传 `job`）**不会**清掉库里已有的 `job`。`replace` 是全量语义，未提供的字段落空串。
- **整个 `judge_data` 缺省 / `null` / 空串 / `{}` / `[]` = 未提供（no-op）**，与「`action: "replace"` + `judges: []`（清空）」不同，注意区分。
- **`POST /cases` + `action: "delete"` 必然报错**：新建案件时该程序必然不存在，返回 `法官不存在或不属于指定案件程序` 并整单回滚（案件不落库）。要在建案时录入法官请用 `replace` 或 `add`。
- 校验规则：`process_code` 必填且 ∈ 程序枚举；`action` ∈ replace/add/delete；`judges` 必须是数组且 ≤ 50 条；`name` 必填（trim 后非空、≤128 字）；`phone`/`job` 各 ≤128 字。
- **校验先于事务，失败整单回滚**（案件主表、本批法官、当事人、自定义字段等本次请求的所有改动一起回滚，零写入）。
- 写入并入请求**既有事务**；`sr_judge` / `sr_related_process` 均无 `org_id` 列，隔离继承父案件的 `org_id`。

| 错误消息 | 触发条件 |
|---------|---------|
| `judge_data 格式无效，必须是 JSON 对象或数组` | JSON 字符串无法解析，或传入非数组/对象 |
| `请指定案件程序 process_code（可选值见 GET /enums 返回的 process_code 枚举）` | `process_code` 缺失/空 |
| `案件程序代码无效，请参考 GET /enums 返回的 process_code 枚举` | `process_code` 不在程序枚举内 |
| `请指定操作类型 action：replace(替换) / add(新增) / delete(删除)` | `action` 缺失/空 |
| `操作类型无效，只允许 replace(替换) / add(新增) / delete(删除)` | `action` 非三值之一 |
| `judges 必须是数组` | `judges` 缺失或非数组 |
| `单次提交的法官数量不能超过 50` | `judges` 超过 50 条 |
| `法官姓名不能为空` / `法官姓名长度不能超过128字` | `name` 校验失败 |
| `法官联系电话长度不能超过128字` / `法官职务长度不能超过128字` | `phone` / `job` 超长 |
| `删除操作需提供法官 id` | `delete` 未提供 `id` |
| `法官不存在或不属于指定案件程序` | `delete` 的 `id` 解码失败或不属于该程序（含 `POST /cases` 传 delete） |

**读回**：`GET /cases/{code}` → `processes[]`（每个审理程序各带 `judges[]`，元素 `{id(hashid), name, phone, job}`；`processes[].id` 即写入时的 `related_process_id` 定位依据，`GET /cases/{code}` 的 `processes[].id` 也是录传票时的 `related_process_id`）；`GET /cases` 列表 → `cb_name`（逗号串文本）。

**示例**（给一审程序整体录入两名法官）：

```bash
# 1. 取程序与现有法官（多程序案件让用户指明审级）
GET /cases/{code}          # → data.processes[]，取 process_code 与 processes[].judges[]
# 2. 全量替换该程序的法官
PATCH /cases/{code} '{"judge_data":{"process_code":101,"action":"replace","judges":[{"name":"张三","phone":"13800138000","job":"审判长"},{"name":"李四"}]}}'
# 3. 只改李四的电话（不传 job → 原有职务保留）
PATCH /cases/{code} '{"judge_data":{"process_code":101,"action":"add","judges":[{"name":"李四","phone":"13900139000"}]}}'
```

> **不可更新字段**：`status`、`host`/`assit`（**主办/协办律师**，我方人员）、`fee_type` 等属独立业务流程，需在 OA 网页端操作，Open API 不开放。这些字段即使传入也会被忽略。
>
> ⚠️ **法官（承办人员）不在此列** —— 它有自己的独立参数 `judge_data`（见上）。`host`/`assit` 不可写指的是「案件层面主办/协办律师的改派」，与法官无关，别因为看到 `host` 被拦就以为法官也写不了。
>
> **结案 / 归档不走本端点**：`g_status` / `j_time` / `ja_status` / `g_time` / `g_user` / `g_address` 也不能通过 `PATCH /cases/{code}` 传入（传入会被忽略）。结案、归档及其取消有**独立端点**：`POST /cases/{code}/close` 与 `POST /cases/{code}/archive`（见上文），且当律所开启对应审批流程时这两个端点会被拒绝。
>
> 至少提供一个字段。更新前须向用户展示变更摘要并确认。`unit_name` 与 `unit_type` 必须同时提供，单独传任一项不会写入。

**响应**: 返回更新后的案件完整数据（同 GET /cases/{code} 的 data 结构）。

### POST /cases - 创建案件

Scope: `cases.write`

创建新案件。走**直接 POST + enums 引导**范式（案件基础信息不走 create-form 两步流程）。创建前应先调用 `GET /enums` 获取枚举字典（取 `case_type` 案件类型、`case_unit_type` 受理单位类型等），并向用户展示人类可读的确认信息后再提交。若要写入**自定义字段**，先调 `GET /cases/create-form` 获取字段定义（键/类型/选项/必填），按其 schema 取值。

> **律所拥有者可跨子团队建案**：owner 的 PAT 传可选请求参数 `org_id`（hashid）可把新案件归属到本所内任意子团队（案件与主办 related_worker 均归属目标 org）；不在全所集合则报错 `"目标组织不在本所范围"`；未传默认归属 PAT 绑定 org。非 owner 传非自身 org 同样报错。

> **创建的案件一律是「在办」**：本端点不支持传结案/归档相关字段（`j_time`/`ja_status`/`g_time`/`g_user`/`g_address` 均不在参数内，传入无效）。若要录入**已结案/已归档**的案件，须在创建后链式补调 `POST /cases/{code}/close` 与（或）`POST /cases/{code}/archive` 写入对应日期——否则案件状态会一直显示「在办」。

**请求头**:

```
Authorization: Bearer {PAT_TOKEN}
Content-Type: application/json
```

**路径**: `POST /cases`

**请求参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | int | 是 | 案件类型: 1=民事, 2=商事, 3=仲裁, 4=刑事, 5=行政（只允许这五个值） |
| privyc_data | string | 是 | 当事人 JSON 字符串（见下方子结构表），至少一个对象含非空 `name` |
| case_name | string | 否 | 案件名。留空时系统按当事人"原告名 诉 被告名"自动拼接，识别不出原被告用"类型+日期"兜底 |
| c_num | string | 否 | **案件编号**（OA 界面「案件编号」列，最大 128 字）。支持创建时自定义（首尾空白自动 trim）；留空（不传/`null`/空串/纯空白）由系统按组织序号自动生成 |
| anyou | string | 否 | 案由（最大 64 字） |
| anhao | string | 否 | 案号（最大 128 字）。**会一并写进审理程序行**（OA「案号」列读的是程序行；只写主表 OA 看不到，详见「案件程序 / 案号 的两套存储」） |
| degree | int | 否 | 等级: 0=次要, 1=一般, 2=重要 |
| charge_desc | string | 否 | 收费描述（最大 100 字） |
| c_amount | number | 否 | 标的额（数字） |
| w_fee | number | 否 | 代理费（数字） |
| fee_mark | string | 否 | 收费备注（最大 256 字） |
| fee_subject | string | 否 | 收费标的物（最大 32 字） |
| charge_data | string/array | 否 | **收费方式明细**（JSON 字符串或数组，**全量替换**语义，见下方「收费方式（charge_data）说明」） |
| process_code | int | 否 | 审理程序代码（参考 GET /enums）。**会一并建出审理程序行**，使 OA 的「案件程序」列有值。传了 `anhao` 但没传它 → 归到「其它」 |
| case_mark | string | 否 | 案件备注 |
| pr_time | string | 否 | **委托时间（接案/委案日期）**，`YYYY-MM-DD`。**不传/传空 → 当天**（建案必须有值；注意与 PATCH 不同，PATCH 不允许传空，见 PATCH 的「委托时间（pr_time）」） |
| judge_data | string/object | 否 | **法官（承办人员）录入**（契约见 PATCH /cases/{code} 的「法官/承办人员（judge_data）」，POST 与 PATCH **同一份契约**）。建案时只能传 `action: "replace"` 或 `add`（`delete` 必然报错） |
| stage_text | string | 否 | 初始阶段文本 |
| org_id | string | 否 | **律所拥有者专属**：目标组织 ID（hashid），把新案件归属到本所内任意子团队；不在全所集合则报错「目标组织不在本所范围」；未传默认 PAT 绑定 org。非 owner 只能传自身 org（或不传） |
| custom_fields | string/object | 否 | 自定义字段值 JSON（契约见 PATCH /cases/{code} 的 `custom_fields` 写入说明；键支持 `cusfields_id_{hashid}` 或裸 hashid）。创建时所有必填字段（schema `required=true`）必须提供且非空 |
| custom_tag | string/array | 否 | 案件分类标签（数组自动拼接为逗号串） |

**`privyc_data` 子结构**（JSON 数组，序列化为字符串传入）:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 至少一个对象非空 | 当事人名称 |
| type | int | 否 | **是否我方委托方**：`1=委托方（我方代理）`、`2=对方当事人`。与 `c_type`（诉讼地位）相互独立、**显式传入后绝不被 `c_type` 覆盖**（代理被告时被告传 `1`、原告传 `2`）。未传且传了 `c_type` 时才按攻防位缺省推导（进攻方→1、防御方→2、其他→1），均未传则默认 `1` |
| c_type | int/string | 否 | **诉讼地位/属性**（二审/再审/执行及代理被告案件建议必传；未传则落列默认 0）。**双收**：数字代码（`112`）或中文名（`"上诉人"`）等价。枚举见下表。自动拼案件名时优先按 `c_type` 攻防位排「攻方 诉 防方」（即使代理被告也不会拼反）。非法值（不在枚举）→ 整单失败，案件不创建 |
| short_name | string | 否 | 简称 |
| dsr_type | int | 否 | 1=个人, 2=单位 |
| sex | int | 否 | 性别 |
| nation | string | 否 | 民族 |
| card_num | string | 否 | 证件号码 |
| phone | string | 否 | 联系电话 |
| email | string | 否 | 邮箱 |
| address | string | 否 | 地址 |
| legal_man | string | 否 | 法定代表人 |
| mark | string | 否 | 备注 |

**`c_type` 委托方属性枚举**（双收：代码或中文名；与 OA 网页端/XLS 导入同一套）：

| 段位 | 代码 → 名称 |
|------|------------|
| 民事·进攻方 | 111原告 / 112上诉人 / 113申请人 / 114再审申请人 / 115原审原告 / 116共同原告 / 117申请执行人 |
| 民事·防御方 | 121被告 / 122被上诉人 / 123被申请人 / 124再审被申请人 / 125原审被告 / 126共同被告 / 127被执行人 |
| 民事·其他参与人 | 131第三人 / 132法定代理人 / 133委托代理人 / 134其它 / 135异议人 / 136复议人 |
| 刑事·进攻方 | 211被害人 / 212自诉人 / 213原告人 / 214申诉人 / 215公诉人 |
| 刑事·防御方 | 221犯罪嫌疑人 / 222被告人 / 223上诉人 / 224原审被告人 |
| 刑事·其他参与人 | 231第三人 / 232法定代理人 / 233委托代理人 / 234其它 |

> **中文名重名的消歧**（上诉人/第三人/法定代理人/委托代理人/其它 各有民事、刑事两个代码）：**按案件类型取段**——刑事案（type=4）取 2xx 段（"上诉人"→223），其他案件取 1xx 段（"上诉人"→112）。只存在一个代码的名称（如"申请执行人"117）不受影响。**录入二审/执行案件时建议直接用中文名**（用户口中就是"上诉人/被上诉人/申请执行人"），无需查表。
>
> 典型用法：
> - 代理原告（一审）：`[{"name":"张三","type":1,"c_type":"原告"},{"name":"李四","type":2,"c_type":"被告"}]`
> - **代理被告（一审）**：`[{"name":"稀庆峰","type":2,"c_type":"原告"},{"name":"俞越","type":1,"c_type":"被告"}]`（俞越显示「被告 + 委托方」，稀庆峰显示「原告」，自动案件名仍为「稀庆峰 诉 俞越」）
> - 二审（代理上诉人）：`[{"name":"李凯达","type":1,"c_type":"上诉人"},{"name":"展创未来","type":2,"c_type":"被上诉人"}]`（若代理被上诉人，把展创未来设为 `type:1`、李凯达设为 `type:2`）
> - 执行案：`[{"name":"李海平","type":1,"c_type":"申请执行人"},{"name":"某公司","type":2,"c_type":"被执行人"}]`（若代理被执行人，互换 `type`）

> **自动生成（客户端不要传）**：`case_code`（系统生成的 16 位案件唯一标识，用于路径参数 `{code}`）、案件名（未传 `case_name` 时拼接）、主办律师 related_worker（自动 = PAT 调用者，使创建后案件对创建人可见）。
>
> **案件编号 `c_num`**：支持创建时自定义传入（≤128 字）；留空（不传/`null`/纯空白）才由系统按组织序号自动生成。

**成功响应**:

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "case_code": "aBcDeFgH12345678",
    "c_num": "AJ20260616001",
    "id": "J3GGbB3j",
    "case_name": "张三 诉 李四"
  }
}
```

**错误响应**:

| 错误消息 | 说明 |
|---------|------|
| 案件类型无效，只允许 1-5 | `type` 缺失或不在合法范围 |
| 案件编号格式无效 | `c_num` 传入数组/对象/布尔等非法类型 |
| 案件编号长度不能超过128字 | `c_num` trim 后超过 128 字符 |
| 当事人名称不能为空 | `privyc_data` 为空或所有对象 name 均为空 |
| 案由长度不能超过 64 | `anyou` 超长 |
| 案号长度不能超过 128 | `anhao` 超长 |
| 自定义字段id不存在 | `custom_fields` 的键不在当前可用字段定义集（先调 GET /cases/create-form） |
| 自定义字段「XX」的值无效，只允许：… / 为必填，不能为空 / 日期类型字段错误 | 自定义字段值校验失败（选项外取值 / 必填缺失或传空 / datetime 格式错误），整单失败不落库 |

> 缺少 `cases.write` scope 时返回 `code:"3"`（权限不足）。

**curl 示例**:

```bash
echo '{"type":1,"privyc_data":"[{\"name\":\"张三\",\"type\":1},{\"name\":\"李四\",\"type\":2}]","anyou":"借款纠纷"}' > /tmp/case_req.json
curl -s -X POST "{BASE}/cases" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d @/tmp/case_req.json
```

### GET /cases/{code}/stages - 案件阶段列表

Scope: `cases.read`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | string | 是 | 路径参数，case_code |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 阶段 ID（hashid） |
| cid | string | 案件 ID（hashid） |
| name | string | 阶段名称 |
| type | int | 类型 |
| active | int | 是否当前阶段 (1=是) |
| index | int | 排序序号 |

### POST /cases/{code}/close - 案件结案 / 取消结案

Scope: `cases.close` | **高危操作，需二次确认**

把案件标记为**已结案**，或**取消结案**。案件状态不存独立字段，而是由 `j_time`（结案时间）派生：`j_time` 非空即「已结案」（`g_time` 非空则为「已归档」，优先级更高）。

> **律所开启结案审批时本端点不可用**：若案件所属律所开启了「结案审批」，调用被直接拒绝（报错见下表），须引导用户到 OA 网页端提交结案申请走审批流程。AI **不代提交审批单**，后端也不做部分放行。
>
> **权限范围**：与 `PATCH /cases/{code}` 同口径 —— 律所拥有者（owner）的 PAT 可操作全所（顶层律所 + 直接子团队）任意案件；非 owner 只能操作本 org 且自己参与的案件。个人空间与团队版无审批开关，始终可用。

**参数**（均可选；三字段各自独立解析）:

| 参数 | 类型 | 未提供 | 显式传 `null` 或 `""` | 合法值 |
|------|------|--------|----------------------|--------|
| j_time | string | 案件未结案 → 取**当天**；已结案 → 保持原值 | **清空 → 取消结案** | `YYYY-MM-DD` |
| ja_status | int | 不改动 | 置为 `0`（其它） | `0`~`5` |
| suc_amount | number | 不改动 | 清空 | 数值且 `>= 0`（`0` 是合法值） |

`ja_status` 取值:

| 值 | 含义 |
|----|------|
| 0 | 其它 |
| 1 | 达成诉求 |
| 2 | 部分达成诉求 |
| 3 | 未达成诉求 |
| 4 | 未委托 |
| 5 | 终止委托 |

> **「未提供」≠「显式清空」**：不传该参数 = 不动它；传 `null` 或 `""` = 清空它。**取消结案 = 显式传 `"j_time": null`**。
>
> ⚠️ **不要把空字符串当作「占位」传进来** —— `"j_time": ""` 等于取消结案。只想改结案状态/胜诉金额时，**不要传 `j_time` 键**。

**取消结案的前置条件**:

- 案件已归档（`g_time` 非空）→ 报错 `案件已归档，请先取消归档再取消结案`（先调 `/archive` 取消归档）
- 案件本就未结案 → 报错 `案件当前未结案，无需取消结案`

**报错**:

| 场景 | msg |
|------|-----|
| 案件不存在 / 无权操作 | `案件不存在或无权操作` |
| 律所已开启结案审批 | `该律所已开启结案审批，无法通过 AI 助手结案。请在案件云 OA 端提交结案申请，走审批流程。` |
| j_time 格式非法 | `结案日期格式无效，请使用 YYYY-MM-DD` |
| ja_status 越界 | `结案状态值无效，合法值为 0~5` |
| suc_amount 非法 | `胜诉金额必须是不小于 0 的数值` |
| 取消结案但案件已归档 | `案件已归档，请先取消归档再取消结案` |
| 取消结案但案件未结案 | `案件当前未结案，无需取消结案` |
| 最终无任何字段实际变更（如对已结案案件传空 body） | `没有可更新的字段` |

**示例请求**:

```bash
POST /cases/aBcDeFgH12345678/close
{
  "j_time": "2026-09-21",
  "ja_status": 1,
  "suc_amount": 10000
}
```

取消结案:

```bash
POST /cases/aBcDeFgH12345678/close
{
  "j_time": null
}
```

**响应**: 返回结案后的案件完整数据（同 `GET /cases/{code}` 的 data 结构），可直接读取 `g_status` / `g_status_text` / `j_time` / `ja_status` 确认结果。

> **AI 操作不会出现在案件「动态」时间线**：open API 的操作记在 Open API 专属日志中，不写 OA 的 `sr_oplogs`，因此案件详情页的「动态」看不到 AI 的结案记录。若用户需要留痕在动态里，请引导其在 OA 端操作。

### POST /cases/{code}/archive - 案件归档 / 取消归档

Scope: `cases.archive` | **高危操作，需二次确认**

把案件标记为**已归档**，或**取消归档**。归档由 `g_time`（归档时间）派生：`g_time` 非空即「已归档」。

> **律所开启归档审批时本端点不可用**：同 `/close`，被直接拒绝，须引导用户到 OA 提交归档申请。
>
> **归档不要求先结案**（与 OA 一致）：未结案案件可直接归档，此时 `j_time` 为空、`g_time` 非空，状态显示为「归档」。
>
> **归档审批与结案审批是两个独立开关**：律所可能只开了其中一个，另一个端点仍可用。

**参数**（均可选；三字段各自独立解析）:

| 参数 | 类型 | 未提供 | 显式传 `null` 或 `""` | 合法值 |
|------|------|--------|----------------------|--------|
| g_time | string | 案件未归档 → 取**当天**；已归档 → 保持原值 | **清空 → 取消归档** | `YYYY-MM-DD` |
| g_user | int | 案件 `g_user` 为空 → 取**调用者 uid**；已有值 → 保持原值 | 清空 | 正整数（uid） |
| g_address | string | 不改动 | 清空为 `""` | 最长 128 字 |

> **取消归档会同时清空三个字段**：显式传 `"g_time": null` 时，`g_time`、`g_user`、`g_address` **一并清空**（与 OA 删除归档申请的回滚口径一致），避免留下孤立的归档人/保管地。

**取消归档的前置条件**: 案件本就未归档 → 报错 `案件当前未归档，无需取消归档`。

**报错**:

| 场景 | msg |
|------|-----|
| 案件不存在 / 无权操作 | `案件不存在或无权操作` |
| 律所已开启归档审批 | `该律所已开启归档审批，无法通过 AI 助手归档。请在案件云 OA 端提交归档申请，走审批流程。` |
| g_time 格式非法 | `归档日期格式无效，请使用 YYYY-MM-DD` |
| g_user 非法 | `归档人无效` |
| g_address 超长 | `档案保管地长度不能超过128字` |
| 取消归档但案件未归档 | `案件当前未归档，无需取消归档` |
| 最终无任何字段实际变更 | `没有可更新的字段` |

**示例请求**:

```bash
POST /cases/aBcDeFgH12345678/archive
{
  "g_time": "2026-09-21",
  "g_address": "档案室 A-03"
}
```

取消归档:

```bash
POST /cases/aBcDeFgH12345678/archive
{
  "g_time": null
}
```

**响应**: 返回归档后的案件完整数据（同 `GET /cases/{code}` 的 data 结构）。

> ⚠️ **新 scope 需重新生成 PAT**：`cases.close` / `cases.archive` 是本次新增的权限项。**已有 PAT 令牌不包含它们**，调用这两个端点会返回 scope 鉴权失败。需到 OA「个人设置 > AI管理」编辑令牌勾选新权限，或重新生成令牌。

---

## Case Files 案件附件

> 案件附件管理，支持上传、列表和获取文件链接。文件存储在阿里云 OSS。

### 上传文件到案件（OSS 直传，推荐）

Scope: `cases.write`

**两步直传流**——文件字节直传阿里云 OSS，不经过业务服务器（无 nginx/PHP 大小限制；上限由版本分层：**基础版 10MB / 付费版（有效期内）100MB**，OSS `content-length-range` 硬卡）。`api.py UPLOAD` 已内置此流程，优先使用：

```
python3 scripts/api.py UPLOAD /cases/ABC123/files /path/to/file.pdf '{"folder_id":"J3GGbB3j"}'
```

> **律所拥有者可跨子团队上传**：owner 的 PAT 可对全所任意案件上传附件（保留案件自身 org_id）。非 owner 只能上传到本 org 且自己参与的案件。

**第一步：签发上传凭证** `POST /cases/{code}/files/policy`（JSON body）：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file_name | string | 是 | 原始文件名（含扩展名；`UTF-8''%XX` 编码形态自动解码）。须带主文件名（不能只有扩展名）且 ≤128 字符；扩展名须在白名单 `jpg,jpeg,bmp,png,rar,zip,7z,doc,docx,rtf,txt,xls,xlsx,pdf,mp3,m4a,ppt,pptx,eml,csv` |
| size | int | 是 | 文件字节数（预检分层上限） |
| folder_id | string/int | 否 | 目标文件夹 ID（hashid 或纯数字）。默认 0 = 根目录。不属于该案件的 id → `文件夹不存在或不属于该案件`，不签发凭证 |
| record_id | int | 否 | 关联记录 ID，默认 0 |

响应 `data`：`{host, key, policy, signature, accessid, callback, callback-var, dir, expire, max_size}`——`key` 为服务端生成的对象键（原样使用），`max_size` 为本次上限字节数，`expire` 300 秒。

**第二步：multipart POST 到 `{host}`（OSS PostObject 协议）**，表单域：`key`（原样回传）/ `policy` / `OSSAccessKeyId`（= accessid）/ `signature` / `success_action_status=200` / `callback` / `callback-var` 的**每个变量拆成独立 `x:变量名` 表单域** / `file`（文件内容，**必须放最后**）。成功响应即服务器回调落库结果的透传：`{"code":0,"msg":"上传成功","data":{"id","file_name","ext","size","save_path"}}`。

OSS 层错误为 XML：`EntityTooLarge`（绕过声明 size 直传超限文件）→ 文件超上限；`CallbackFailed` → 文件已上传但落库回调失败，到 OA 核对后再决定是否重试。

**策略端错误响应**（同代理端点口径）：

| 错误消息 | 说明 |
|---------|------|
| 案件不存在或无权限访问 | case_code 无效或无权操作该案件 |
| size 必须是正整数（文件字节数） | size 缺失/非法 |
| 请提供 file_name（原始文件名，含扩展名） | file_name 缺失 |
| 该文件类型不支持上传，请到 OA 网页端上传 | 扩展名不在白名单 |
| 文件名称超过128字符限制，请到 OA 网页端上传 | 文件名过长 |
| 文件名无效：缺少主文件名（文件名不能只有扩展名，如 .docx），请重命名后重新上传 | 文件名只有扩展名 |
| 文件大小超过10MB/100MB限制，请到 OA 网页端上传 | 声明 size 超过版本分层上限 |
| 今日上传文件数已达上限（N个），请到 OA 网页端上传 | 基础 10/天、其他 100/天（回调侧真实计数） |
| 文件夹不存在或不属于该案件 | folder_id 非法 |

### POST /cases/{code}/files - 上传文件到案件（兼容代理路径）

Scope: `cases.write`

经服务器代理转传 OSS 的旧路径，仅作兼容保留——新上传一律走上方直传两步流。代理路径大小上限**按环境不同**：**生产 open.law086.com 实测生效上限 = 应用层 10MB**（宿主 nginx / PHP ini 均放行 ≥11MB，2026-11-09 探测实证）；**测试环境 open.ineedtm.com ≈1MB**（宿主 nginx `client_max_body_size` 默认 1m，≥1M 直接 413，到不了应用）。请求/响应契约不变（multipart `file` + `folder_id`/`record_id`，限制与错误同策略端点口径，上限均一 10MB）。

### GET /cases/{code}/files - 案件附件列表

Scope: `cases.read`

**请求参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| folder_id | string/int | 否 | 按文件夹筛选（hashid 或纯数字 int；传不属于该案件的 id → `文件夹不存在或不属于该案件`，不再静默返回空列表） |
| limit | int | 否 | 每页条数，默认 20 |
| page | int | 否 | 页码，默认 1 |

### GET /cases/{code}/folders - 案件文件夹列表

Scope：`cases.read`

返回该案件的文件夹（平铺数组，靠 `parent_id` 组层级；AI 按名匹配后把 `id` 作为上传的 `folder_id` 直传目标文件夹）。

**响应 data 数组元素**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 文件夹 ID（hashid）。上传文件时作为 `folder_id` 回传 |
| name | string | 文件夹名（≤32 字） |
| parent_id | string | 父文件夹 ID（hashid）；根级文件夹为 `"0"` |

排序 `parent asc, id asc`（同层稳定）。无文件夹时 `data: []`。

> **上传到指定文件夹的正确流程**：用户说"把这份证据传到『证据材料』文件夹"时——① `GET /cases/{code}/folders` 按名匹配（含子文件夹，用 parent_id 判断层级）→ ② `api.py UPLOAD /cases/{code}/files <文件> '{"folder_id":"<该 id>"}'`（直传两步流，folder_id 随 policy 一并校验）。**不要先传根目录再让用户手动拖**；文件名匹配不到时与用户确认文件夹名或引导其在 OA 端先建文件夹（API 不支持建文件夹）。
>
> **存量整理**：已上传的文件挪夹用 `PATCH /cases/{code}/files/{fileId}`；文件夹改名/移动用 `PATCH /cases/{code}/folders/{folderId}`（见下两节）。
>
> **不支持的操作**：删除文件、删除文件夹、创建/重命名文件夹之外——**重命名与移动已支持**（下方两个 PATCH 端点）。仍不支持的：删除（文件/文件夹）、创建文件夹、从模板套用文件夹。

### PATCH /cases/{code}/folders/{folderId} - 重命名/移动文件夹

Scope：`cases.write`

`folderId` 为 hashid（`GET folders` 的 `id`）。两个参数可单传可同传。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 与 parent_id 至少一个 | 新文件夹名（非空，≤32 字） |
| parent_id | string/int | 与 name 至少一个 | 新父文件夹（hashid 或纯数字）；**`0` = 移到根目录** |

**报错**：文件夹不属于该案 / parent_id 非法 → `文件夹不存在或不属于该案件`；把文件夹移到**自身或其子文件夹**下 → `不能把文件夹移动到自身或其子文件夹下`；name 空/超长 → 对应文案；两参数全缺 → `没有可更新的字段`。

**示例**：

```bash
PATCH /cases/{code}/folders/aB3xKp
{"name": "证据材料-2026"}                          # 只改名
{"parent_id": "mN9wRq"}                            # 移到 mN9wRq 夹下
{"name": "证据材料-2026", "parent_id": "0"}         # 改名并移到根
```

**响应**：`{id, name, parent_id}`（与 GET folders 同构，parent_id 根级为 "0"）。移动（含子孙夹与其中文件的层级）由后端自动维护。

### PATCH /cases/{code}/files/{fileId} - 移动文件到文件夹

Scope：`cases.write`

`fileId` 为 hashid（`GET files` 的 `id`）。把**已上传的文件**挪到目标文件夹——存量文件归位用。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| folder_id | string/int | 是 | 目标文件夹（hashid 或纯数字，须属于该案）；**`0` = 移回根目录**（⚠️ 与上传端点不同：这里显式 0 是合法操作"移到根"，不是"未提供"） |

**报错**：文件不属于该案 → `文件不存在或不属于该案件`；目标夹非法 → `文件夹不存在或不属于该案件`；不传 folder_id → `没有可更新的字段`。

**响应**：`{id, file_name, folder_id}`（根为 "0"）。

**成功响应**:

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "current_page": 1,
    "data": [
      {
        "id": "J3GGbB3j",
        "file_name": "合同扫描件",
        "ext": "pdf",
        "save_path": "/uploads/cfile/20260609/abc123.pdf",
        "d_uid": "Xk9mN2pL",
        "created_at": "2026-06-09 14:30",
        "file_url": "https://law086com.oss-cn-hangzhou.aliyuncs.com/uploads/cfile/20260609/abc123.pdf"
      }
    ],
    "total": 1,
    "per_page": 20,
    "last_page": 1
  }
}
```

### GET /cases/{code}/files/{fileId}/url - 获取文件访问链接

Scope: `cases.read`

返回文件的访问 URL。`fileId` 为 hashid 编码的文件 ID。

**成功响应**:

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "file_url": "https://law086com.oss-cn-hangzhou.aliyuncs.com/uploads/cfile/20260609/abc123.pdf",
    "file_name": "合同扫描件.pdf",
    "ext": "pdf"
  }
}
```

**错误响应**:

| 错误消息 | 说明 |
|---------|------|
| 案件不存在或无权限访问 | case_code 无效或无权访问 |
| 文件不存在 | fileId 无效或文件不属于该案件 |

---

## Calendar 日程

### GET /team/members - 团队成员列表

Scope: `calendar.read`

返回当前组织下所有有效成员。**个人空间下不可用**（返回错误）。

**参数**: 无

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| uid | string | 成员 UID（hashid 编码，用于 `GET /calendar?uids=` 参数） |
| real_name | string | 成员姓名 |

**响应示例**:
```json
{
  "code": 0,
  "data": [
    {"uid": "aB3xKp", "real_name": "张三"},
    {"uid": "mN9wRq", "real_name": "李四"}
  ]
}
```

### GET /calendar - 日程列表

Scope: `calendar.read`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start_date | string | 否 | 开始日期 (YYYY-MM-DD) |
| end_date | string | 否 | 结束日期 (YYYY-MM-DD) |
| is_team | int | 否 | 团队视图: 0=个人(默认), 1=团队 |
| uids | string | 否 | 指定团队成员，逗号分隔的 hashid（来自 `GET /team/members` 返回的 uid 字段，如 `aB3xKp,mN9wRq`） |
| type | int | 否 | 关联类型筛选: 0=不关联, 1=案件, 2=项目, 3=客户 |
| linkid | string | 否 | 关联资源 ID（hashid），配合 type 使用，筛选指定案件/项目/客户的记录 |
| hstatus | int | 否 | 状态: 0=待办, 1=已办 |
| keyword | string | 否 | 按标题搜索 |
| limit | int | 否 | 每页条数，默认 20 |

> **注意**: 不要使用 `today=1` 或 `this_week=1` 快捷参数，服务端过滤不精确。应始终用 `start_date`/`end_date` 传入具体日期范围。

**按实体查记录**: 通过 `type`+`linkid` 组合筛选，可查看案件/项目/客户的关联记录：

```bash
# 查案件的办案记录
GET /calendar?type=1&linkid={case_hashid}

# 查项目的关联记录
GET /calendar?type=2&linkid={project_hashid}

# 查客户的关联记录
GET /calendar?type=3&linkid={client_hashid}
```

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 日程 ID（hashid 编码） |
| rcode | string | 日程编码 |
| title | string | 日程标题 |
| content | string | 日程内容 |
| htime | int | 开始时间戳 |
| endtime | int | 结束时间戳（0 表示无结束时间） |
| htime_text | string | 开始时间文本；全天日程为 YYYY-MM-DD，否则为 YYYY-MM-DD HH:mm |
| endtime_text | string | 结束时间文本；全天日程为 YYYY-MM-DD，否则为 YYYY-MM-DD HH:mm |
| huser | string | 主办人 UID（hashid 编码） |
| huser_text | string | 主办人姓名 |
| assit | string | 协办人 UID 列表（hashid 编码，逗号分隔） |
| assit_text | string | 协办人姓名（逗号分隔） |
| type | int | 关联类型: 0=不关联, 1=案件, 2=项目, 3=客户 |
| type_text | string | 关联类型文本：不关联/案件/项目/客户 |
| linkid | string | 关联资源 ID（hashid 编码） |
| hstatus | int | 状态: 0=待办, 1=已办 |
| hstatus_text | string | 状态文本：待办/已办 |
| time_cost | int | 时间花费（小时，保留1位小数） |
| time_cost_text | string | 时间花费可读格式，如 "1.5小时"、"0小时" |
| case_name | string | 关联案件名称（仅 type=1 时有值） |
| allday | int | 是否全天: 0=否, 1=是 |
| allday_text | string | 是否全天文本：全天/空 |
| remind_time | string | 提醒时间（Y-m-d H:i:s；无提醒为 null） |
| repeat_rule | string/json | 重复规则 |
| is_private | int | 是否私密: 0=否, 1=是 |
| add_uid | string | 创建人 UID（hashid 编码） |
| stage | string | 阶段 ID（hashid 编码，0 表示无阶段） |
| created_at | string | 创建时间 |

> **展示建议**: 优先使用 `htime_text`/`endtime_text` 显示时间，`huser_text`/`assit_text` 显示负责人，`type_text`+`case_name` 显示关联信息。这些字段已由后端处理好，无需二次转换。
>
> **AI 使用建议**：本端点是**分页接口**，只取首页、用 `start_date`/`end_date`/`type`+`linkid`/`hstatus`/`keyword` 缩小范围，禁止全量翻页。判断命中数用响应 `total`。详见「认证与通用规范 > 分页约定」。

### POST /calendar - 创建日程

Scope: `calendar.write`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 日程标题（最大 200 字符，不可为空） |
| htime | string | 是 | 开始时间 (YYYY-MM-DD HH:mm) |
| endtime | string | 是 | 结束时间 (YYYY-MM-DD HH:mm)，必须 >= htime |
| content | string | 否 | 日程内容 |
| linkid | string | 否 | 关联案件/项目/客户的 ID（hashid） |
| type | int | 是 | 关联类型: 0=不关联, 1=案件, 2=项目, 3=客户（只允许这四个值） |
| rtype | string | 否 | 工作摘要/分类 |
| time_cost | int | 否 | 时间花费（分钟），必须 >= 0 |
| hstatus | int | 否 | 状态: 0=待办(默认), 1=已办（只允许这两个值） |
| assit | string | 否 | 协办人UID列表，逗号分隔的 hashid（来自 GET /team/members，如 "aB3xKp,mN9wRq"） |
| huser | string | 否 | 主办人 UID（hashid，单人，来自 GET /team/members）。⚠️ **团队/律所管理员或拥有者可用**（含律所顶层 OWNER 全所范围），用于"派活/指派主办"场景；非管理员/拥有者传入会被忽略（主办人恒为调用者本人）。详见下方「主办人指派规则」 |
| allday | int | 否 | 是否全天: 0=否, 1=是（默认 0）。传 1 时 `htime`/`endtime` 只取日期：开始归零为 00:00:00、结束归到当天 23:59:59，`time_cost` 强制为 0 |
| remind_time | string | 否 | 提醒时间，格式 `YYYY-MM-DD HH:mm[:ss]`，必须是未来时间（建议至少提前 5 分钟）。不传=不提醒；传空串/null=清空。`hstatus=1`（已办）时强制清空。`remind` 不是本接口字段，不要传 |
| org_id | string | 否 | **律所拥有者专属**：目标组织 ID（hashid），把新日程归属到本所内任意子团队；不在全所集合则报错「目标组织不在本所范围」；未传默认 PAT 绑定 org。非 owner 只能传自身 org（或不传） |
| related_process_id | string | 否 | 关联的**案件程序** ID（hashid，来自 `GET /cases/{code}` 的 `processes[].id`）。仅 `type=1`（案件日程）有效。**录传票/开庭必填**——见下方「传票/开庭日程」 |
| sync_trial_time | int | 否 | `1` = 把本日程的 `htime` 回写为该程序的开庭日期；`0`/不传 = 只关联不回写。只允许 0/1，且必须与 `related_process_id` 同传 |

> **传票/开庭日程（录开庭时间）**：录"传票 / 开庭"这类记录时**必须**走 `related_process_id` + `sync_trial_time=1`，否则该记录**不会出现在 APP「待开庭」**——「待开庭」读的是**案件程序的开庭日期**（`related_process.trial_time`），不是日程本身。日程列表与待办清单不受影响。
>
> 流程：
> 1. `GET /cases/{code}` → 在 `processes[]` 里找 `has_trial_time=1` 的程序（多个开庭类程序时让用户指明是哪个审级）；`trial_time` 是该程序**已有**的开庭日期
> 2. 若 `trial_time` 已有值，**先向用户确认是否覆盖**（后端不二次确认，`sync_trial_time=1` 即视为已确认）
> 3. `POST /calendar`：`type=1` + `linkid`=案件 id + `related_process_id`=该程序 id + `htime`=开庭时间 + `sync_trial_time=1`
>
> **「待开庭」的显示条件**（工作台既有口径，非 bug）：开庭日期 ≥ 今天，**且案件未结案、未归档**。已结案/已归档案件的传票不会出现在待开庭。
>
> 相关报错：程序不属于该案件 → `程序不存在或不属于该案件`；程序非开庭类却要同步 → `该程序不支持开庭日期同步（非开庭类程序）`；`type` 非 1 却传了程序 → `关联程序仅支持案件类日程（type=1）`；传 `sync_trial_time=1` 但没传程序 → `同步开庭日期需指定关联程序 related_process_id`；`sync_trial_time` 非 0/1 → `sync_trial_time 只允许 0 或 1`。
>
> 成功但同步失败（极少数库故障）→ `日程已保存，但开庭日期同步失败，请重试或到 OA 端同步`（此时日程已创建，**不要重复创建**，重试同一同步即可）。

> **律所拥有者跨子团队关联案件（type=1）**：owner 关联全所内任意子团队的案件时**无需传 `org_id`**，后端会自动把新日程归属到案件所在子团队（待办归属跟随案件）；协办人(assit)校验按案件自身 org（属于案件所在子团队才合法）。非 owner 仍按原严格校验——关联案件必须 ∈ 自身 org，否则报「关联案件不存在或不属于当前组织」。

**主办人指派规则（管理员/拥有者）**：

`POST /calendar` 创建待办/办案记录时，**主办人（`huser`）**默认 = 调用者本人。团队/律所管理员或拥有者（PAT 绑定本 org，含律所顶层 OWNER 全所范围）可指定主办人，使被指定的员工成为待办主办并能在「我的待办」中看到。确定优先级（管理员/拥有者身份下）：

1. 传了 `huser`（hashid，来自 `GET /team/members`）→ 解码并校验属于目标 org 后使用
2. 未传 `huser` 但传了 `assit` → `huser` = `assit` 解码后的第一个员工
3. 都没传 → 回落调用者本人

| 身份/场景 | `huser` 取值 | 说明 |
|-----------|--------------|------|
| 管理员/拥有者 + 传 `huser` | 传入值（解码+校验后） | 精确指定主办，**推荐用于派活场景**（与 `PUT /calendar/{id}` 行为一致） |
| 管理员/拥有者 + 未传 `huser` + 传 `assit` | `assit` 第一个员工 | 兜底场景，多人协办时取第一个 |
| 管理员/拥有者 + 都没传 | 调用者本人 | 兼容现状 |
| 非管理员/拥有者（普通成员） | 调用者本人（**忽略 `huser` 参数**） | 即使传了 `huser` 也会被丢弃 |
| 个人空间（`org_id=0`） | 调用者本人 | 不允许指定他人 |

> **说明**：
> - `add_uid`（创建人）始终 = 调用者，记录"谁派发的"，不受 `huser` 影响。
> - 管理员/拥有者派活后**不**把指派者加入 `assit`，仅 `huser=员工`（指派者靠管理员/全所视图查看该待办）。
> - 同时传 `huser` 和 `assit` 时，`huser` 参数优先。
> - 指定不属于目标 org 的员工时按现有规则拒绝（与 `assit` 校验一致）。

**响应**: 返回创建的日程数据（含自动生成的 rcode、`allday_text`、`htime_text`、`endtime_text`、`remind_time` 等）。

### PUT /calendar/{id} - 更新日程/记录

Scope: `calendar.write`

**这是日程和办案记录的统一更新入口**，支持更新下列字段。`PATCH /records/{id}` 已废弃，所有更新操作统一使用此端点。

> **律所拥有者可跨子团队编辑**：owner 的 PAT 可更新全所任意日程/记录（保留记录自身 org_id）；成员校验按记录自身 org。
>
> **团队/律所管理员或拥有者**：团队拥有者/管理员可更新本 org 任意日程/记录，不限于本人主办或协办；普通成员仍只能更新本 org 且自己参与（主办/协办）的日程。
>
> **跨子团队改关联案件（type=1）**：owner 通过 `linkid`+`type:1` 把记录改关联到全所内任意子团队的案件时，记录自身 org_id **保持不变**（不跟随新案件），但后端允许跨子团队建立关联。非 owner 改关联案件仍按原严格校验（目标案件必须 ∈ 记录自身 org）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 路径参数，日程/记录 ID（hashid） |
| title | string | 否 | 标题（不可传空值） |
| htime | string | 否 | 开始时间（格式必须合法） |
| endtime | string | 否 | 结束时间（必须 >= htime） |
| content | string | 否 | 内容（允许清空） |
| hstatus | int | 否 | 状态: 0=待办, 1=已办（只允许这两个值） |
| time_cost | int | 否 | 时间花费（分钟），必须 >= 0 |
| linkid | string | 否 | 关联资源 ID（hashid） |
| type | int | 否 | 关联类型 |
| huser | string | 否 | 主办人 UID（hashid，单人，来自 GET /team/members），不传则不变。⚠️ 只能指定一个主办人 |
| assit | string | 否 | 协办人UID列表，逗号分隔的 hashid（来自 GET /team/members），传空字符串清空，不传则不变 |
| stage | string | 否 | 案件阶段 ID（hashid，来自 GET /cases/{code}/stages），传空字符串清空 |
| allday | int | 否 | 是否全天: 0=否, 1=是。传 1 时按最终 `htime`/`endtime` 的日期归一化为全天（00:00:00 - 23:59:59），`time_cost` 强制为 0；未传保持原值 |
| remind_time | string | 否 | 提醒时间，格式 `YYYY-MM-DD HH:mm[:ss]`，必须是未来时间（建议至少提前 5 分钟）。不传=保持原值；传空串/null=清空；`hstatus=1` 时强制清空 |
| related_process_id | string | 否 | 关联/改关联的**案件程序** ID（hashid，来自 `GET /cases/{code}` 的 `processes[].id`）。仅 `type=1` 有效。改关联只影响本次指定的程序，旧程序的开庭日期不受影响。契约与报错同 `POST /calendar` 的「传票/开庭日程」 |
| sync_trial_time | int | 否 | `1` = 把本日程的 `htime`（未传时用记录原 `htime`）回写为该程序的开庭日期；只允许 0/1，需与 `related_process_id` 同传 |

> 至少提供一个更新字段（**只传 `related_process_id` 也算有更新**，用于把既有日程补关联到程序，或配 `sync_trial_time=1` 重推开庭日期）。
> 只传 `remind_time` 或只传 `allday` 也算有更新，不再返回「没有可更新的字段」。
> `remind` 不是案件云字段；请统一使用 `remind_time`。

**响应**: 返回更新后的完整数据（含 `stage_name`、`huser_text`、`assit_text`、`allday_text`、`htime_text`、`endtime_text`、`remind_time` 等）。

---

## Clients 客户

### GET /clients - 客户列表

Scope: `clients.read`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | string | 否 | 按名称/编号/联系方式搜索 |
| mark | int | 否 | 标识: 1=单位, 2=个人 |
| type | int | 否 | 类型: 1=签约, 2=意向, 3=潜在, 4=终止 |
| degree | int | 否 | 等级: 1=次要, 2=一般, 3=重要, 4=核心 |
| page | int | 否 | 页码，默认 1 |
| limit | int | 否 | 每页条数，默认 20 |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 客户 ID（hashid） |
| name | string | 客户名称 |
| code | string | 客户编码 |
| c_num | string | 客户编号 |
| mark | int | 标识: 1=单位, 2=个人 |
| type | int | 类型: 1=签约, 2=意向, 3=潜在, 4=终止 |
| degree | int | 等级 |
| contact | string | 联系方式 |
| address | string | 地址 |
| industry | string | 行业 ID（逗号分隔） |
| org_id | int | 组织 ID |
| created_at | string | 创建时间 |

> **AI 使用建议**：本端点是**分页接口**，只取首页、用 `keyword`/`mark`/`type`/`degree` 缩小范围，禁止全量翻页。判断命中数用响应 `total`。详见「认证与通用规范 > 分页约定」。

### GET /clients/{code} - 客户详情

Scope: `clients.read`

路径参数使用客户 `code`（非 id）。

**参数**: 路径参数 `code` = 客户编码（必填）

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 客户 ID（hashid） |
| name | string | 客户名称 |
| code | string | 客户编码 |
| c_num | string | 客户编号 |
| mark | int | 标识: 1=单位, 2=个人 |
| type | int | 类型: 1=签约, 2=意向, 3=潜在, 4=终止 |
| degree | int | 等级 |
| contact | string | 联系方式 |
| address | string | 地址 |
| card_num | string | 证件号码 |
| industry | string | 行业 |
| from | int | 来源分类 ID |
| from_text | string | 来源文本 |
| c_start_time | string | 合同起始日期 |
| c_end_time | string | 合同终止日期 |
| org_id | int | 组织 ID |
| created_at | string | 创建时间 |

### GET /clients/{code}/contacts - 客户联系人

Scope: `clients.read`

获取指定客户下的联系人列表。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| code | string | 是 | 路径参数，客户编码 |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 联系人 ID |
| name | string | 联系人姓名 |
| mobile | string | 手机号 |
| phone | string | 座机号 |
| email | string | 邮箱 |
| address | string | 地址 |
| position | string | 职位 |
| cl_id | string | 所属客户 ID（hashid） |
| is_default | int | 是否默认联系人 |

### PATCH /clients/{code} - 更新客户

Scope: `clients.write`

> **律所拥有者可跨子团队编辑**：owner 的 PAT 可 PATCH 全所任意客户（保留客户自身 org_id）。非 owner 只能编辑本 org 且自己参与的客户。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 否 | 客户名称（不可传空值，最大 200 字） |
| mark | int | 否 | 标识: 1=单位, 2=个人（只允许这两个值） |
| type | int | 否 | 类型: 1=签约, 2=意向, 3=潜在, 4=终止（只允许这四个值） |
| degree | int | 否 | 等级: 1=次要, 2=一般, 3=重要, 4=核心（只允许这四个值） |
| address | string | 否 | 地址（最大 500 字） |
| description | string | 否 | 描述/备注（最大 2000 字） |
| contact | string | 否 | 联系方式（最大 100 字） |
| card_num | string | 否 | 证件号码/统一社会信用代码（最大 50 字） |
| industry | string | 否 | 行业 ID |
| from | int | 否 | 来源分类 ID |
| from_text | string | 否 | 来源文本（最大 100 字） |
| legal_per | string | 否 | 法人代表（单位，最大 50 字） |
| sex | int | 否 | 性别: 0=未知, 1=男, 2=女（只允许这三个值） |
| nation | string | 否 | 民族（个人，最大 30 字） |
| c_start_time | string | 否 | 合同起始日期 |
| c_end_time | string | 否 | 合同终止日期（必须 >= c_start_time） |

**响应**: 返回更新后的客户详情（同 GET /clients/{code}）。

### GET /clients/create-form - 获取客户创建表单 schema

Scope: `clients.write`

返回客户创建所需的完整表单结构，包含枚举选项、行业树、自定义字段定义等。AI 创建客户前必须先调用此端点获取 schema。

**参数**: 无

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| form_schema | object | 表单 schema 定义 |
| form_schema.sections | array | 表单分区列表（3个分区） |

**sections 分区结构**:

1. **basic** - 客户基本信息
   - mark (enum, 必填): 客户标识，1=单位, 2=个人
   - name (string, 必填): 客户名称
   - c_num (string): 客户编号，留空自动生成
   - type (enum, 必填): 合作状态，1=签约, 2=意向, 3=潜在, 4=终止
   - degree (enum): 客户重要性，1=次要, 2=一般, 3=重要, 4=核心
   - industry (cascade): 所属行业（树形结构）
   - from_text (string): 客户来源
   - c_start_time (date): 合同起始时间
   - c_end_time (date): 合同结束时间
   - contact (string): 联系电话
   - description (string): 备注
   - 单位专属字段 (depends_on mark=1): address, legal_per, card_num
   - 个人专属字段 (depends_on mark=2): nation, sex, card_num_personal, address_personal

2. **custom** - 自定义信息
   - custom_tag (multi_select): 分类标签
   - dynamic_fields: 组织自定义字段定义（动态生成）

3. **contacts** - 联系人信息（可多个）
   - name, sex, mobile, email, job, address, remark

### POST /clients - 创建客户

Scope: `clients.write`

创建新客户。创建前应先调用 `GET /clients/create-form` 获取表单 schema 并展示确认信息。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 是 | 客户名称 |
| mark | int | 是 | 客户标识: 1=单位, 2=个人 |
| type | int | 否 | 合作状态: 1=签约, 2=意向, 3=潜在, 4=终止 |
| degree | int | 否 | 客户重要性: 1=次要, 2=一般, 3=重要, 4=核心 |
| c_num | string | 否 | 客户编号，留空系统自动生成 |
| industry | string | 否 | 行业 ID（逗号分隔或级联数组） |
| from_text | string | 否 | 客户来源 |
| c_start_time | string | 否 | 合同起始时间 (YYYY-MM-DD) |
| c_end_time | string | 否 | 合同结束时间 (YYYY-MM-DD) |
| contact | string | 否 | 联系电话 |
| description | string | 否 | 备注 |
| address | string | 否 | 地址（单位地址或住所地） |
| legal_per | string | 否 | 法定代表人（单位 mark=1） |
| card_num | string | 否 | 证件号码/统一社会信用代码 |
| sex | int | 否 | 性别: 0=男, 1=女（个人 mark=2） |
| nation | string | 否 | 民族（个人 mark=2） |
| card_num_personal | string | 否 | 证件号码（个人 mark=2，自动映射到 card_num） |
| address_personal | string | 否 | 住所地（个人 mark=2，自动映射到 address） |
| custom_fields | string | 否 | 自定义字段 JSON `{"{id}":"value"}` |
| custom_tag | string/array | 否 | 分类标签 |
| clcontact_data | string | 否 | 联系人 JSON 数组 `[{"name":"xxx","mobile":"xxx"}]` |
| org_id | string | 否 | **律所拥有者专属**：目标组织 ID（hashid），把新客户归属到本所内任意子团队；不在全所集合则报错「目标组织不在本所范围」；未传默认 PAT 绑定 org。非 owner 只能传自身 org（或不传） |

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 新客户 ID（hashid） |
| code | string | 客户编码（用于后续查询） |
| c_num | string | 客户编号 |
| name | string | 客户名称 |

---

## Records 记录

通过记录 ID 直接查询单条记录详情。**所有更新操作已统一到 `PUT /calendar/{id}`**。

### GET /records/{id} - 记录详情

Scope: `records.read`

**参数**: 路径参数 `id` (必填, hashid 编码)

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 记录 ID (hashid) |
| title | string | 标题 |
| content | string | 内容 |
| htime | int | 开始时间（Unix 时间戳） |
| htime_text | string | 开始时间文本 (YYYY-MM-DD HH:mm) |
| endtime | int | 结束时间（Unix 时间戳） |
| endtime_text | string | 结束时间文本 |
| hstatus | int | 状态: 0=待办, 1=已办 |
| hstatus_text | string | 状态文本 |
| type | int | 关联类型: 0=不关联, 1=案件, 2=项目, 3=客户 |
| type_text | string | 关联类型文本 |
| huser | string | 负责人 uid (hashid) |
| huser_text | string | 负责人姓名 |
| assit | string | 协助人 uid 列表 (hashid, 逗号分隔) |
| assit_text | string | 协助人姓名列表 (逗号分隔) |
| time_cost | int | 时间花费（小时，保留1位小数） |
| time_cost_text | string | 时间花费可读格式，如 "1.5小时" |
| linkid | string | 关联 ID (hashid) |
| stage | string | 阶段 ID (hashid) |
| stage_name | string | 阶段名称 |
| creator_name | string | 创建人姓名 |

### PATCH /records/{id} - 更新记录（已废弃）

> **已废弃**，所有更新操作统一使用 `PUT /calendar/{id}`。该端点仍可用但不再迭代新功能。

---

## Projects 项目

### GET /projects - 项目列表

Scope: `projects.read`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | string | 否 | 按项目名称/编号搜索 |
| pr_status | int | 否 | 项目状态: 1=进行中, 2=已结束 |
| pr_type | int | 否 | 项目类型（category ID） |
| degree | int | 否 | 等级: 0=次要, 1=一般, 2=重要 |
| page | int | 否 | 页码，默认 1 |
| limit | int | 否 | 每页条数，默认 20 |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 项目 ID（hashid） |
| pr_code | string | 项目编号 |
| pr_name | string | 项目名称 |
| pr_status | int | 状态: 1=进行中, 2=已结束 |
| pr_status_text | string | 状态文本 |
| pr_type | int | 项目类型（category ID） |
| pr_type_text | string | 项目类型文本 |
| degree | int | 等级: 0=次要, 1=一般, 2=重要 |
| degree_text | string | 等级文本 |
| start_time | string | 开始时间 |
| end_time | string | 结束时间 |
| client_name | string | 关联客户名称 |
| host_text | string | 负责人姓名 |
| created_at | string | 创建时间 |

> **AI 使用建议**：本端点是**分页接口**，只取首页、用 `keyword`/`pr_status`/`pr_type`/`degree` 缩小范围，禁止全量翻页。判断命中数用响应 `total`。详见「认证与通用规范 > 分页约定」。

### GET /projects/{code} - 项目详情

Scope: `projects.read`

通过 `pr_code` 获取项目详情，包含项目团队、关联客户及联系人。

**参数**: 路径参数 `code` = `pr_code`（必填）

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 项目 ID（hashid） |
| pr_code | string | 项目编号 |
| pr_name | string | 项目名称 |
| pr_status | int | 状态: 1=进行中, 2=已结束 |
| pr_status_text | string | 状态文本 |
| pr_type | int | 项目类型（category ID） |
| pr_type_text | string | 项目类型文本 |
| degree | int | 等级: 0=次要, 1=一般, 2=重要 |
| degree_text | string | 等级文本 |
| start_time | string | 开始时间 |
| end_time | string | 结束时间 |
| stage_text | string | 当前阶段 |
| require_des | string | 需求描述 |
| funding | decimal | 经费 |
| mark | string | 备注 |
| workers | array | 项目团队成员 |
| workers[].uid | string | 成员 UID（hashid） |
| workers[].name | string | 成员姓名 |
| workers[].role | int | 角色ID: 8=负责人, 9=协助人 |
| workers[].role_text | string | 角色文本 |
| client | object | 关联客户信息（含联系人），无关联客户时为 null |
| client.id | string | 客户 ID（hashid） |
| client.code | string | 客户编码 |
| client.name | string | 客户名称 |
| client.contacts | array | 客户联系人列表 |
| created_at | string | 创建时间 |

### PATCH /projects/{code} - 更新项目

Scope: `projects.write`

> **律所拥有者可跨子团队编辑**：owner 的 PAT 可 PATCH 全所任意项目（保留项目自身 org_id）。非 owner 只能编辑本 org 且自己参与的项目。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pr_name | string | 否 | 项目名称（不可传空值，最大 200 字） |
| pr_type | int | 否 | 项目类型（category ID） |
| pr_status | int | 否 | 状态: 1=进行中, 2=已结束（只允许这两个值） |
| start_time | string | 否 | 开始时间 |
| end_time | string | 否 | 结束时间（必须 >= start_time） |
| stage_text | string | 否 | 当前阶段 |
| require_des | string | 否 | 需求描述（最大 2000 字） |
| funding | decimal | 否 | 经费 |
| degree | int | 否 | 等级: 0=次要, 1=一般, 2=重要（只允许这三个值） |
| mark | string | 否 | 备注（最大 500 字） |

> 至少提供一个字段。

**响应**: 返回更新后的项目完整详情。

### GET /projects/create-form - 获取项目创建表单 schema

Scope: `projects.write`

返回项目创建所需的完整表单结构，包含项目类型树、客户列表、自定义字段、收费参数等。AI 创建项目前必须先调用此端点获取 schema。

**参数**: 无

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| form_schema | object | 表单 schema 定义 |
| form_schema.sections | array | 表单分区列表（6个分区） |

**sections 分区结构**:

1. **basic** - 项目基本信息
   - pr_name (string, 必填): 项目名称
   - pr_type (cascade, 必填): 项目类型（树形结构，取最后一级 ID）
   - pr_status (enum, 必填): 项目状态，1=进行中, 2=已结束
   - funding (number, 必填): 项目经费（元）
   - start_time (date): 开始时间，默认今天
   - end_time (date): 结束时间，默认今天+1年
   - stage_text (string): 当前阶段
   - p_num (string): 项目编号，留空自动生成
   - degree (enum): 紧急程度，0=次要, 1=一般, 2=重要
   - mark (string): 备注

2. **custom** - 自定义信息
   - custom_tag (multi_select): 分类标签
   - dynamic_fields: 组织自定义字段定义（动态生成）

3. **client** - 关联客户
   - cl_id (select): 关联已有客户（下拉选项为当前律师的客户列表）

4. **contacts** - 项目联系人（可多个）
   - name, mobile, email, address, remark

5. **fee** - 收费信息
   - fee_type_list (multi_enum): 收费方式（1=定额, 2=风险, 3=计时, 4=计件, 5=免费）
   - c_amount (number): 标的额
   - fee_subject (string): 标的物
   - w_fee (number): 代理费
   - charge_desc (string): 收费简介
   - fee_mark (string): 收费备注
   - charge_data (grouped): 各收费方式的具体参数（JSON 数组）

6. **receivables** - 应收款信息（可多个）
   - title (string): 款项名称
   - r_amount (number): 应收金额
   - r_date (date): 约定收款日期
   - remark (string): 备注

### POST /projects - 创建项目

Scope: `projects.write`

创建新项目。创建前应先调用 `GET /projects/create-form` 获取表单 schema 并展示确认信息。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pr_name | string | 是 | 项目名称 |
| pr_type | int/array | 是 | 项目类型 ID（级联数组自动取最后一级） |
| pr_status | int | 是 | 项目状态: 1=进行中, 2=已结束 |
| funding | number | 是 | 项目经费 |
| start_time | string | 否 | 开始时间 (YYYY-MM-DD)，默认今天 |
| end_time | string | 否 | 结束时间 (YYYY-MM-DD)，默认今天+1年 |
| stage_text | string | 否 | 当前阶段 |
| p_num | string | 否 | 项目编号，留空系统自动生成 |
| degree | int | 否 | 紧急程度: 0=次要, 1=一般, 2=重要 |
| mark | string | 否 | 备注 |
| cl_id | int/string | 否 | 关联客户 ID |
| custom_fields | string | 否 | 自定义字段 JSON |
| custom_tag | string/array | 否 | 分类标签 |
| clcontact_data | string | 否 | 联系人 JSON 数组 |
| charge_data | string | 否 | 收费配置 JSON 数组 |
| receive_data | string | 否 | 应收款 JSON 数组 |
| org_id | string | 否 | **律所拥有者专属**：目标组织 ID（hashid），把新项目归属到本所内任意子团队；不在全所集合则报错「目标组织不在本所范围」；未传默认 PAT 绑定 org。非 owner 只能传自身 org（或不传） |

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 新项目 ID（hashid） |
| pr_code | string | 项目编码（用于后续查询） |
| p_num | string | 项目编号 |
| pr_name | string | 项目名称 |

---

## Finance 财务

> **权限门槛（重要）**：**全部 `/finance*` 接口仅对团队版/律所版顶层拥有者开放**（独立团队拥有者 / 律所顶层拥有者，含存量接口与 `PUT /finance/receiverecord/{id}`）。个人空间、团队/律所管理员、财务角色、普通成员及律所下非顶层拥有者的子团队负责人调用会返回 HTTP 403（`code: 3`，`"财务接口仅对团队版/律所版拥有者开放"`），且在 OA 端 PAT 管理页不可勾选 `finance.*` scope。
>
> **多团队筛选与标识**：律所顶层拥有者默认查看全所（顶层 + 所有直接子团队）；全部财务列表与分析端点均支持可选参数 `org_id`（逗号分隔 hashid，按子团队筛选，越权报 `"目标组织不在本所范围"`），列表项对律所拥有者自动附带 `org_name`。按团队名查询前先调 `GET /finance/orgs` 反查 `org_id`。
>
> **日期跨度上限**：所有支持日期范围筛选的财务列表与分析接口，开始日期到结束日期**最长跨度 1 年**（≤366 天），超限返回 `code: 1`。

### GET /finance/orgs - 可见组织/子团队列表

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

返回当前拥有者可见的组织列表（顶层 + 所有直接子团队），供按团队名反查 `org_id` 传入其他财务端点。

**参数**: 无

**响应 data 字段**（数组）:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 组织 ID（hashid） |
| name | string | 组织/子团队名称 |
| type | int | 1=团队, 2=律所 |
| type_text | string | 组织类型文本 |
| is_top | bool | 是否顶层组织 |

### GET /finance/expenses - 费用支出列表

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

**分页接口**（默认 `limit=20`，最大 `100`）+ 返回**全量命中 `sum` 汇总**（非仅当前页）。日期跨度最长 1 年。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| org_id | string | 否 | 组织/子团队 ID（逗号分隔 hashid，仅律所全所范围内合法） |
| linktype | string | 否 | 关联类型，逗号分隔: 1=案件, 2=项目, 3=客户 |
| linkid | string | 否 | 关联业务 ID（hashid），配合单一 `linktype` 使用 |
| link_keyword | string | 否 | 关联案件/项目/客户名称模糊搜索 |
| title / keyword | string | 否 | 费用名称模糊搜索 |
| uid | string | 否 | 支出人 UID（逗号分隔 hashid） |
| payer | string | 否 | 承担方，逗号分隔: 1=本人, 2=客户, 3=单位 |
| rstatus | string | 否 | 报销状态，逗号分隔: 0=无需报销, 1=待报销, 2=已报销 |
| amount_min / amount_max | number | 否 | 金额区间 |
| start_date / end_date | string | 否 | 发生日期 `hdate` 区间（`YYYY-MM-DD`，最长 1 年；亦兼容 `time_range` JSON） |
| page / limit | int | 否 | 页码（默认 1）/ 每页条数（默认 20，最大 100） |

**响应 data 字段**:

- 标准分页字段：`data`、`current_page`、`per_page`、`total`、`last_page`
- `sum`（全量命中汇总）：`amount`（总支出）、`client_amount`（客户承担）、`actual_cost`（实际成本）、`wait_reimburse`（待报销）、`done_reimburse`（已报销）
- `data[]` 列表项：`id`、`org_id`、`org_name`（仅律所拥有者）、`linktype`/`linktype_text`、`linkid`/`linkid_text`/`linkid_info`、`title`、`amount`、`hdate`、`payer`/`payer_text`、`rstatus`/`rstatus_text`、`uid`/`uid_text`、`remark`、`firm_apply`（`feid_code`/`feid_status`/`feid_status_text`）、`created_at`

### GET /finance/expenses/{id} - 费用支出详情

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

**参数**: 路径参数 `id`（hashid，必填）

**响应**: 返回单条费用支出完整字段（同列表项结构）。

### GET /finance/distributions - 收入分配列表

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

按应收款分组返回分配明细（对齐 OA `receiptDistributions/index`）。**分页接口**（默认 `limit=20`，最大 `100`）+ **全量命中 `sum` 汇总**。日期跨度最长 1 年。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| org_id | string | 否 | 组织/子团队 ID（逗号分隔 hashid） |
| receivable_id | string | 否 | 应收款 ID（hashid） |
| linktype | string | 否 | 关联类型，逗号分隔: 1=案件, 2=项目, 3=客户 |
| linkid | string | 否 | 关联业务 ID（hashid），配合单一 `linktype` 使用 |
| link_keyword | string | 否 | 关联业务名称搜索 |
| title / keyword | string | 否 | 应收款项名称搜索 |
| type | string | 否 | 分配类型模糊搜索（如 `律师提成费`/`律所管理费`/`其他`） |
| uid | string | 否 | 分配律师 UID（逗号分隔 hashid） |
| amount_min / amount_max | number | 否 | 分配金额区间 |
| start_date / end_date | string | 否 | 分配日期区间（`YYYY-MM-DD`，最长 1 年；亦兼容 `distribute_date` JSON） |
| page / limit | int | 否 | 页码（默认 1）/ 每页条数（默认 20，最大 100） |

**响应 data 字段**:

- 标准分页字段：`data`、`current_page`、`per_page`、`total`、`last_page`
- `sum`（全量命中汇总）：`r_amount`（应收金额）、`effective_amount`（可分配金额）、`distribute_amount`（已分配金额）、`n_distribute_amount`（待分配金额）
- `data[]` 分组项：`receivable_id`、`org_id`、`org_name`（仅律所拥有者）、`linktype`/`linktype_text`、`linkid`/`linkid_text`/`linkid_info`、`title`、`r_amount`、`effective_amount`、`distribute_amount`、`n_distribute_amount`、`distributions[]`（`id`/`type`/`uid`/`uid_text`/`amount`/`ratio`/`distribute_date`/`remark`）

### GET /finance/fundflow - 收支流水列表

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

合并展示实收记录（收入）与费用支出（支出），按发生日期倒序。**分页接口**（默认 `limit=20`，最大 `100`）+ **全量命中 `sum` 汇总**。日期跨度最长 1 年。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| org_id | string | 否 | 组织/子团队 ID（逗号分隔 hashid） |
| type | string | 否 | 收支类型，逗号分隔: 1=收入, 2=支出（默认全部） |
| linktype | string | 否 | 关联类型，逗号分隔: 1=案件, 2=项目, 3=客户 |
| linkid | string | 否 | 关联业务 ID（hashid），配合单一 `linktype` 使用 |
| link_keyword | string | 否 | 关联业务名称搜索 |
| title / keyword | string | 否 | 款项/费用名称搜索 |
| uid | string | 否 | 收款人/支出人 UID（逗号分隔 hashid） |
| amount_min / amount_max | number | 否 | 金额区间 |
| start_date / end_date | string | 否 | 发生日期区间（`YYYY-MM-DD`，最长 1 年；亦兼容 `time_range` JSON） |
| page / limit | int | 否 | 页码（默认 1）/ 每页条数（默认 20，最大 100） |

**响应 data 字段**:

- 标准分页字段：`data`、`current_page`、`per_page`、`total`、`last_page`
- `sum`（全量命中汇总）：`income`（总收入）、`expense`（总支出）、`net`（净流入 = 收入 - 支出）
- `data[]` 列表项：`id`、`type`（1收入/2支出）、`type_text`、`title`、`amount`、`hdate`、`uid`/`uid_text`、`org_id`、`org_name`（仅律所拥有者）、`linktype`/`linktype_text`、`linkid`/`linkid_text`/`linkid_info`、`receivable_id`（仅收入）

### GET /finance/analytics - 全量财务统计分析

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

**一次调用**聚合返回 OA 财务统计四大板块（汇总指标与占比分布 + 律师收支排行 + 业务收支排行 + 月度收支趋势），减少 AI 多轮调用。日期跨度最长 1 年。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start_date / end_date | string | 否 | 统计日期区间（`YYYY-MM-DD`，最长 1 年；缺省时趋势默认近 12 个月） |
| org_id | string | 否 | 组织/子团队 ID（逗号分隔 hashid） |
| huser / uid | string | 否 | 按参与律师筛选（逗号分隔 hashid） |
| type | int | 否 | 业务类型: 0=全部(默认), 1=案件, 2=项目, 3=客户 |
| approval_status | int | 否 | **律所审批口径**：留空/0=全部（默认）；`2`=仅统计审批已通过的记录（收款 `firmreciept.status=1`、开票 `firmbill.status=2`、支出 `firmexpense.status=2`；应收不受影响） |
| top_limit | int | 否 | 排行条数，默认 10，最大 20 |

**响应 data 字段**:

- `summary`：`yd_amount`（约定/应收）、`ds_amount`（待收）、`ys_amount`（已收）、`kp_amount`（开票）、`total_expense`（总支出）、`client_expense`（客户承担）、`wait_reimburse`（待报销）、`done_reimburse`（已报销）、`actual_cost`（实际成本）、`service_profit`（服务收益）、`booked_profit`（入账收益）、`expense_distribution`（支出分布 Top10）、`payer_distribution`（成本承担分布）、`reimbursed_distribution`（已报销费用分布）、`income_distribution`（收益分布 Top10）
- `top_users`：`income[]`、`expense[]`（每项 `{uid, name, amount}`）
- `top_business`：`income[]`、`expense[]`（每项 `{linktype, linktype_text, id, code, name, amount}`）
- `trend`：月度数组 `[{month, income, expense, net}]`
- `filters`：本次实际生效的筛选条件回显

### GET /finance/overview - 单业务财务概览

Scope: `finance.read`（仅团队版/律所版顶层拥有者）

按单个案件/项目/客户查询完整财务概览（对齐 OA `GET /oa/finance`）。**级联口径**：项目自动汇总名下关联案件；客户自动汇总名下关联案件与项目。日期跨度最长 1 年。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| linktype | int | 是 | 关联类型: 1=案件, 2=项目, 3=客户 |
| linkid | string | 是 | 关联业务 ID（hashid） |
| start_date / end_date | string | 否 | 日期区间（`YYYY-MM-DD`，最长 1 年） |

**响应 data 字段**:

- `link_info`：`{linktype, linktype_text, id, name, code, org_id, org_name?}`
- 收支与收益：`yd_amount`、`ys_amount`、`ds_amount`、`kp_amount`、`total_expense`、`client_expense`、`actual_cost`、`wait_reimburse`、`done_reimburse`、`service_profit`、`booked_profit`
- 分配汇总：`effective_amount`（可分配）、`distribute_amount`（已分配）、`n_distribute_amount`（待分配）
- 占比分布：`expense_by_title`、`expense_by_payer`、`income_by_title`、`distribution_by_type`

### GET /finance - 财务记录列表

Scope: `finance.read`

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| status | int | 否 | 状态: 1=待认领, 2=审核中, 3=已通过 |
| charge_type | string | 否 | 收费类型（模糊匹配） |
| page | int | 否 | 页码，默认 1 |
| limit | int | 否 | 每页条数，默认 20 |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 记录 ID（hashid） |
| org_id | int | 组织 ID |
| status | int | 状态: 1=待认领, 2=审核中, 3=已通过 |
| status_text | string | 状态文本 |
| payer | string | 付款方 |
| to_payer | string | 收款方 |
| amount | decimal | 金额 |
| currency | string | 币种 |
| charge_type | string | 费用类型 |
| check_no | string | 支票号 |
| confirm_uid | string | 确认人 UID（hashid） |
| confirm_uid_text | string | 确认人姓名 |
| sk_date | string | 收款日期 |
| files | array | 关联文件 |

### GET /finance/{id} - 财务记录详情

Scope: `finance.read`

**参数**: 路径参数 `id`（hashid，必填）

**响应**: 返回单条财务记录的完整字段。

### GET /finance/receivables - 应收款列表

Scope: `finance.read`

返回符合条件的全部数据（不分页）。日期筛选范围最长 1 年。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| linktype | string | 否 | 关联类型，逗号分隔: 1=案件, 2=项目, 3=客户（默认全部） |
| linkid | string | 否 | 关联资源 ID（hashid），配合 linktype 使用 |
| receivable_status | string | 否 | 应收款状态，逗号分隔: 1=全部未收回, 2=部分收回, 3=全部收回 |
| title | string | 否 | 款项名称模糊搜索（同 keyword） |
| keyword | string | 否 | 同 title |
| link_keyword | string | 否 | 关联资源名称搜索（案件名/项目名/客户名） |
| amount_ys | string/json | 否 | 应收金额范围 `{"start":0,"end":99999}` |
| sk_uid | string | 否 | 收款人 UID（hashid） |
| yd_time_range | string/json | 否 | 约定收款日期范围 `{"start":"2026-01-01","end":"2026-12-31"}`（最长1年） |
| ss_time_range | string/json | 否 | 实收日期范围 `{"start":"2026-01-01","end":"2026-12-31"}`（最长1年） |
| amount_ss | string/json | 否 | 实收金额范围 `{"start":0,"end":99999}`（仅已收款记录） |

**响应 data 字段**:

```json
{
  "data": [
    {
      "id": "hashid",
      "org_id": "hashid",
      "linktype": 1,
      "linktype_text": "案件",
      "linkid": "hashid",
      "linkid_text": "案件名称",
      "linkid_info": {"name": "案件名称", "code": "CASE001"},
      "title": "律师费",
      "r_amount": "50000.00",
      "status": 1,
      "status_text": "全部未收回",
      "amount_r": 30000,
      "d_amount": "20000.00",
      "actual_amount": 30000,
      "pending_amount": "20000.00",
      "is_overdue": 1,
      "record_list": [
        {
          "id": "hashid",
          "amount": 30000,
          "kp_amount": 0,
          "kp_date": null,
          "r_date": "2026-03-01",
          "date_r": "2026-03-01",
          "uid": 10,
          "uid_text": "张律师",
          "status": 2,
          "status_text": "已收款",
          "title": "律师费【第1笔】",
          "overdue_status": 1
        }
      ]
    }
  ],
  "sum": {
    "r_amount": 50000,
    "actual_amount": 30000,
    "pending_amount": 20000,
    "amount_r": 30000,
    "record_amount": 30000
  }
}
```

### GET /finance/receivables/{id} - 应收款详情

Scope: `finance.read`

**参数**: 路径参数 `id` (必填，hashid)

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 应收款 ID（hashid） |
| linktype | int | 关联类型: 1=案件, 2=项目, 3=客户 |
| linkid | string | 关联资源 ID（hashid） |
| title | string | 款项名称 |
| r_amount | decimal | 应收金额 |
| status_text | string | 状态: 待收款/部分收款/已收完 |
| total_amount | decimal | 应收总额 |
| received_amount | decimal | 已收总额 |
| remaining_amount | decimal | 剩余应收 |
| payment_records | array | 收款记录列表 |
| case_info | object | 案件信息（linktype=1时） |
| client_info | object | 客户信息（linktype=3 或案件关联时） |
| project_info | object | 项目信息（linktype=2时） |

### GET /finance/receiverecord - 收款记录列表

Scope: `finance.read`

返回符合条件的全部数据（不分页）。日期筛选范围最长 1 年。与 OA receiverecord 列表逻辑一致。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| record_status | string | 否 | 收款记录状态，逗号分隔（1=待收款, 2=已收款）。注意：`status` 参数不用于筛选 |
| overdue_status | int | 否 | 过期状态: 1=未过期, 2=已过期 |
| linktype | string | 否 | 关联类型，逗号分隔: 1=案件, 2=项目, 3=客户 |
| uid | int | 否 | 收款人 UID |
| title | string | 否 | 款项名称模糊搜索 |
| link_keyword | string | 否 | 关联资源名称搜索 |
| kp_date | string/json | 否 | 开票日期范围 `{"start":"...","end":"..."}`（最长1年） |
| yd_time_range | string/json | 否 | 约定收款日期范围（最长1年） |
| ss_time_range | string/json | 否 | 实收日期范围（最长1年） |
| amount_ys | string/json | 否 | 应收金额范围 |
| amount_ss | string/json | 否 | 实收金额范围 |
| orderBy | string | 否 | 排序字段，默认 `date_r desc` |

> **参数说明**: `record_status` 筛选收款记录状态（receiverecord.status）；应收款状态请使用 `receivable_status`。`status` 参数在此端点不参与筛选。

**响应 data 字段**:

```json
{
  "data": [
    {
      "id": "hashid",
      "receivable_id": "hashid",
      "linkid": "hashid",
      "linktype": 1,
      "linktype_text": "案件",
      "linkid_text": "案件名称",
      "linkid_code": "CASE001",
      "title": "律师费【第1笔】",
      "amount": 30000,
      "kp_amount": 0,
      "kp_date": null,
      "r_date": "2026-03-01",
      "date_r": "2026-03-01",
      "uid": 10,
      "uid_text": "张律师",
      "status": 2,
      "status_text": "已收款",
      "overdue_status": 1,
      "remark": "",
      "amount_r": 30000,
      "d_amount": 20000,
      "receivable_actual_amount": 30000,
      "receivable_pending_amount": 20000,
      "record_actual_amount": 30000,
      "record_pending_amount": 0,
      "firm_apply": {
        "fbid_code": 0,
        "fbid_status": 0,
        "fbid_status_text": "-",
        "frid_status": 0,
        "frid_status_text": "-"
      }
    }
  ],
  "sum": {
    "r_amount": 50000,
    "amount_r": 30000,
    "d_amount": 20000,
    "actual_amount": 30000,
    "pending_amount": 20000
  }
}
```

### GET /finance/receiverecord/{id} - 收款记录详情

Scope: `finance.read`

**参数**: 路径参数 `id` (必填，hashid)

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 记录 ID（hashid） |
| linkid | string | 应收款 ID（hashid） |
| amount | decimal | 收款金额 |
| kp_amount | decimal | 开票金额 |
| kp_date | string | 开票日期 |
| r_date | string | 约定收款日期 |
| date_r | string | 实际收款日期 |
| uid | int | 收款人 UID |
| status | int | 状态 |
| status_text | string | 状态文本 |
| overdue_status | int | 过期状态: 1=未过期, 2=已过期 |
| remark | string | 备注 |
| receivable_title | string | 所属应收款项名称 |
| r_amount | decimal | 所属应收款总额 |
| link_info | object | 关联资源信息（案件/项目/客户） |

### PUT /finance/receiverecord/{id} - 更新收款记录

Scope: `finance.write`

> **注意**：该端点目前**不跨子团队**——按记录父级 receivable 的 org_id 与 PAT 主 org_id 等值校验。律所拥有者也只能更新本 org（PAT 绑定 org）下的收款记录；跨子团队编辑为二期。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 路径参数，记录 ID（hashid） |
| amount | decimal | 否 | 收款金额 |
| kp_amount | decimal | 否 | 开票金额 |
| kp_date | string | 否 | 开票日期（传空清空） |
| r_date | string | 否 | 约定收款日期（传空清空） |
| date_r | string | 否 | 实际收款日期（有值自动设为已收款，无值自动设为待收款） |
| uid | int | 否 | 收款人 |
| remark | string | 否 | 备注 |
| status | int | 否 | 状态（不传时由 date_r 自动推断） |

> 至少提供一个字段。更新后自动同步父表应收款的计算字段。

### GET /finance/summary - 财务摘要

Scope: `finance.read`

返回当前组织维度的财务汇总数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start_date | string | 否 | 开始日期 `YYYY-MM-DD` |
| end_date | string | 否 | 结束日期 `YYYY-MM-DD` |
| case_id | int | 否 | 按案件筛选 |

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| total_receivable | decimal | 应收总额 |
| total_received | decimal | 已收总额 |
| total_expense | decimal | 支出总额 |
| total_receivable_remaining | decimal | 剩余应收 |
| by_status | object | 按状态分组: pending/partial/paid 各含 count 和 amount |
| by_case | array | 案件应收 Top 10（含 case_id, case_name, total_amount, received_amount, remaining_amount） |
| by_month | array | 近6个月收款趋势（含 month 和 amount） |

---

## Search & Enums 搜索与枚举

### GET /search - 统一搜索

Scope: `cases.read`

跨资源搜索案件名称、案件编号（`c_num`）、案号等。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | string | 是 | 搜索关键词 |
| type | string | 否 | 搜索范围: case=案件(默认), client=客户, all=全部 |
| limit | int | 否 | 返回条数，默认 10 |

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| cases | array | 匹配的案件列表（含 id, case_name, type, g_status） |
| clients | array | 匹配的客户列表（含 id, name, mark） |

### GET /enums - 枚举数据字典

Scope: 任意已授权 scope

返回系统中所有枚举定义，供客户端缓存使用。

**参数**: 无

**响应 data 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| case_type | object | 案件类型: {1:"民事案件", 2:"商事案件", 3:"仲裁案件", 4:"刑事案件", 5:"行政案件"} |
| case_g_status | object | 案件状态: {1:"在办", 2:"结案", 3:"归档"} |
| case_fee_type | object | 收费类型: {1:"定额收费", 2:"风险收费", 3:"计时收费", 4:"计件收费", 5:"免费"} |
| case_unit_type | object | 受理单位: {1:"法院", 2:"检察院", 3:"公安机关", 4:"仲裁机构", 5:"调解机构", 6:"鉴定机构", 7:"行政机构"} |
| case_degree | object | 案件等级: {0:"次要", 1:"一般", 2:"重要"} |
| case_ja_status | object | 结案状态: {0:"其它", 1:"达成诉求", 2:"部分达成诉求", 3:"未达成诉求", 4:"未委托", 5:"终止委托"} |
| record_type | object | 记录关联类型: {0:"不关联", 1:"案件", 2:"项目", 3:"客户"} |
| record_hstatus | object | 记录状态: {0:"待办", 1:"已办"} |
| client_mark | object | 客户标识: {1:"单位", 2:"个人"} |
| client_type | object | 客户类型: {1:"签约", 2:"意向", 3:"潜在", 4:"终止"} |
| client_degree | object | 客户等级: {1:"次要", 2:"一般", 3:"重要", 4:"核心"} |
| finance_status | object | 财务状态: {1:"待认领", 2:"审核中", 3:"已通过"} |
| receivable_type | object | 应收类型: {1:"合同律师费", 2:"计量收费", 3:"风险收费", 4:"代付费用", 5:"协商增收"} |

---

## Contracts 合同

### GET /contracts - 合同列表

Scope: `contracts.read`

返回当前用户有权查看的所有合同（不分页，全量返回）。

**数据权限**：
- **普通员工**：返回自己跟进的客户或项目关联的合同（通过 RelatedWorker）
- **管理员**：返回组织下所有合同；支持 `follow_uid` 指定跟进人筛选
- **律所拥有者（顶层律所 org + OWNER 角色，全所范围始终开启）**：返回范围展开为「顶层律所 + 所有直接子团队 org」下的全部合同（扁平一层）；跨子团队合同的客户/项目姓名解析仍遵循 CM-1（按 `member_role.org_id` 维度过滤）。详见「认证与通用规范 > 数据可见范围」。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| client_keyword | string | 否 | 按关联客户名称搜索（用户明确提到"客户"时使用） |
| project_keyword | string | 否 | 按关联项目名称搜索（用户明确提到"项目"时使用） |
| keyword | string | 否 | 模糊搜索（同时匹配客户名称和项目名称，不确定是客户还是项目时使用） |
| follow_uid | string | 否 | 指定跟进人筛选（hashid，仅管理员可用，传入后按该员工的客户/项目过滤） |

**响应 data 字段** (列表项):

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 合同 ID（hashid） |
| code | string | 合同编码 |
| title | string | 合同名称 |
| amount | number | 合同金额（元），可能为 null |
| num | string | 合同编号 |
| part_a | string | 签约甲方 |
| part_b | string | 签约乙方 |
| sign_at | string | 起始日期 |
| sign_at_text | string | 起始日期（YYYY-MM-DD） |
| end_time | string | 终止日期 |
| end_time_text | string | 终止日期（YYYY-MM-DD） |
| cp_content | string | 合作内容 |
| fee_terms | string | 重要条款 |
| status | int | 合作状态: 1=未执行, 2=履行中, 3=已终止 |
| status_text | string | 状态文本 |
| period | int | 合同期限（年） |
| is_extend | int | 是否自动延期 |
| extend_at | string | 自动延期期限 |
| cl_id | string | 关联客户 ID（hashid） |
| pr_id | string | 关联项目 ID（hashid） |
| case_id | string | 关联案件 ID（hashid） |
| add_uid | string | 创建者 ID（hashid） |
| client | object | 关联客户信息（id/code/name），可能为 null |
| project | object | 关联项目信息（id/pr_code/name），可能为 null |

**示例请求**:

```bash
# 查看所有合同
GET /contracts

# 模糊搜索（不确定是客户还是项目）
GET "/contracts?keyword=华为"

# 明确按客户名称搜索
GET "/contracts?client_keyword=华为"

# 明确按项目名称搜索
GET "/contracts?project_keyword=建筑工程"

# 管理员按跟进人筛选
GET "/contracts?follow_uid=J3GGbB3j"
```

**示例响应**:

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "id": "abc123",
      "code": "aBcDeFgH12345678",
      "title": "法律服务委托合同",
      "amount": 50000,
      "status": 2,
      "status_text": "履行中",
      "sign_at_text": "2024-01-15",
      "end_time_text": "2025-01-15",
      "cp_content": "提供法律顾问服务",
      "client": {"id": "xyz789", "code": "cL12345678", "name": "某某公司"},
      "project": null
    }
  ]
}
```

---

### POST /contracts - 创建合同

Scope: `contracts.write`

创建一份新合同。`cl_id` 和 `pr_id` 至少填一个。所有 ID 支持 hashid 或数字格式。

**请求参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 合同名称（最长 128 字） |
| cl_id | string | 条件必填 | 关联客户 ID（与 pr_id 至少填一个） |
| pr_id | string | 条件必填 | 关联项目 ID（与 cl_id 至少填一个） |
| case_id | string | 否 | 关联案件 ID |
| num | string | 否 | 合同编号 |
| part_a | string | 否 | 签约甲方 |
| part_b | string | 否 | 签约乙方 |
| amount | number | 否 | 合同金额（元） |
| cp_content | string | 否 | 合作内容 |
| fee_terms | string | 否 | 重要条款 |
| sign_at | string | 否 | 起始日期（YYYY-MM-DD） |
| end_time | string | 否 | 终止日期（YYYY-MM-DD） |
| period | int | 否 | 合同期限（年） |
| status | int | 否 | 合作状态: 1=未执行, 2=履行中, 3=已终止 |
| is_extend | int | 否 | 是否自动延期 |
| extend_at | string | 否 | 自动延期期限 |
| org_id | string | 否 | **律所拥有者专属**：目标组织 ID（hashid），把新合同归属到本所内任意子团队；不在全所集合则报错「目标组织不在本所范围」；未传默认 PAT 绑定 org。非 owner 只能传自身 org（或不传） |

**归属校验**：普通员工只能关联自己跟进的客户/项目，管理员只能关联本组织的客户/项目。律所拥有者可关联全所内任意子团队的客户/项目。

**示例请求**:

```bash
POST /contracts
{
  "title": "法律服务委托合同",
  "cl_id": "xyz789",
  "amount": 50000,
  "part_a": "某某公司",
  "sign_at": "2024-01-15",
  "end_time": "2025-01-15",
  "status": 2
}
```

**示例响应**:

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "id": "abc123",
    "code": "aBcDeFgH12345678",
    "title": "法律服务委托合同"
  }
}
```

---

### PATCH /contracts/{code} - 更新合同

Scope: `contracts.write`

更新指定合同的部分字段。路径参数使用合同 `code`（非 id）。

**数据权限**：普通员工只能更新自己跟进的客户/项目关联的合同，管理员可更新组织下所有合同。**律所拥有者可跨子团队编辑**全所任意合同（保留合同自身 org_id；变更 cl_id/pr_id 时新客户/项目必须 ∈ 全所集合）。

**请求参数**（均可选，支持部分更新）:

| 参数 | 类型 | 说明 |
|------|------|------|
| title | string | 合同名称（不可清空） |
| cl_id | string | 关联客户 ID（传空字符串清空） |
| pr_id | string | 关联项目 ID（传空字符串清空） |
| case_id | string | 关联案件 ID（传空字符串清空） |
| num | string | 合同编号 |
| part_a | string | 签约甲方 |
| part_b | string | 签约乙方 |
| amount | number | 合同金额 |
| cp_content | string | 合作内容 |
| fee_terms | string | 重要条款 |
| sign_at | string | 起始日期 |
| end_time | string | 终止日期 |
| period | int | 合同期限 |
| status | int | 合作状态: 1, 2, 3 |
| is_extend | int | 是否自动延期 |
| extend_at | string | 自动延期期限 |

**归属校验**：变更 cl_id/pr_id 时会校验新客户/项目的归属权。

**示例请求**:

```bash
PATCH /contracts/aBcDeFgH12345678
{
  "status": 3,
  "amount": 60000
}
```

**示例响应**:

```json
{
  "code": 0,
  "msg": "更新成功",
  "data": null
}
```

---

## V1 兼容说明

### 端点变更

| V1 | V2 | 变化 |
|----|----|------|
| PUT /cases/{id} | PATCH /cases/{id} | 方法改为 PATCH |
| GET /calendar | GET /calendar | 新增 isTeam 团队视图参数 |
| POST /calendar | POST /calendar | 无变化 |
| POST /documents/generate | (保留) | V2 不再迭代，仍可用 |

### Scope 变更

| V1 Scope | V2 Scope | 说明 |
|----------|----------|------|
| cases.read | cases.read | 无变化 |
| cases.write | cases.write | 无变化 |
| calendar.sync | calendar.read + calendar.write | 拆分为读写两个 |
| documents.generate | documents.generate | 保留，V2 不迭代 |
| finance.read | finance.read | 无变化 |
| (新增) | clients.read | V2 新增 |
| (新增) | clients.write | V2 新增 |
| (新增) | projects.read | V2 新增 |
| (新增) | projects.write | V2 新增 |
| (新增) | dashboard.read | V2 新增 |

> 旧 `calendar.sync` 等效于同时拥有 `calendar.read` + `calendar.write`。

### V2 新增端点

- GET /dashboard
- GET /team/members (团队成员列表)
- POST /cases (创建案件)
- PATCH /cases/{id} (替代 PUT)
- GET /cases/{id}/stages
- GET /cases/create-form (案件自定义字段 schema)
- PUT /calendar/{id}
- GET /clients
- GET /clients/{id}
- GET /clients/{id}/contacts
- GET /clients/create-form
- POST /clients
- GET /projects
- GET /projects/{code}
- GET /projects/create-form
- POST /projects
- PATCH /projects/{code}
- GET /finance/receivables
- GET /finance/receivables/{id}
- GET /finance/receiverecord
- GET /finance/receiverecord/{id}
- PUT /finance/receiverecord/{id}
- GET /finance/summary
- GET /search
- GET /enums

---

## Scope 权限对照表

| Scope | 说明 | 涉及端点 |
|-------|------|----------|
| cases.read | 查看案件列表、详情、搜索 | GET /cases, GET /cases/{id}, GET /cases/{id}/stages, GET /search |
| cases.write | 创建、更新案件 | POST /cases, PATCH /cases/{id}, GET /cases/create-form |
| cases.close | 案件结案 / 取消结案 | POST /cases/{code}/close |
| cases.archive | 案件归档 / 取消归档 | POST /cases/{code}/archive |
| calendar.read | 查看日程和团队成员 | GET /team/members, GET /calendar |
| calendar.write | 创建/更新日程 | POST /calendar, PUT /calendar/{id}（删除日程未对外开放：`DELETE /calendar/{id}` 路由未注册） |
| clients.read | 查看客户信息和联系人 | GET /clients, GET /clients/{id}, GET /clients/{id}/contacts |
| clients.write | 更新客户信息、创建客户 | PATCH /clients/{id}, GET /clients/create-form, POST /clients |
| projects.read | 查看项目列表和详情 | GET /projects, GET /projects/{code} |
| projects.write | 更新项目信息、创建项目 | PATCH /projects/{code}, GET /projects/create-form, POST /projects |
| finance.read | 查看财务数据（仅团队版/律所版顶层拥有者） | GET /finance/orgs, GET /finance/expenses, GET /finance/expenses/{id}, GET /finance/distributions, GET /finance/fundflow, GET /finance/analytics, GET /finance/overview, GET /finance, GET /finance/{id}, GET /finance/receivables, GET /finance/receivables/{id}, GET /finance/receiverecord, GET /finance/receiverecord/{id}, GET /finance/summary |
| finance.write | 更新收款记录（仅团队版/律所版顶层拥有者） | PUT /finance/receiverecord/{id} |
| dashboard.read | 每日概览 | GET /dashboard |
| documents.generate | 生成文书模板 | POST /documents/generate (V1 保留) |
| contracts.read | 查看合同列表 | GET /contracts |
| contracts.write | 创建、更新合同 | POST /contracts, PATCH /contracts/{code} |
