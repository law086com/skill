---
name: law086
version: 2.13.1
display_name: 案件云-律师案件日程团队管理
display_name_en: Law086 AI Assistant
description_zh: '让律师通过自然语言操作案件云：查询案件列表和详情、创建案件（支持自定义案件编号）、更新案件进度/状态和案件编号、更新委托时间（接案/委案日期）、读写案件程序与案号、读写法官（承办人员）信息、读写案件自定义字段、案件结案与归档（含取消）、管理日程和办案记录（含录传票/开庭时间）、查看和更新客户信息、创建客户、查看项目信息、创建项目、查看财务记录/应收款/费用支出/收入分配/收支流水/财务统计分析与单业务财务概览（仅团队版/律所版拥有者）、收款记录管理、生成文书模板、查询合同、新增合同、更新合同。'
description_en: 'Let lawyers operate Case Cloud (law086) through natural language: query case lists and details, create cases (with optional custom case number), update case progress, status, and case number, update the engagement/filing date, read and write the case proceeding and case number, read and write judges (court handlers), read and write case custom fields, close and archive cases (including undo), manage schedules and case records, view and update client information, create clients, view project information, create projects, query finance records, receivables, expenses, income distributions, fundflow, finance analytics and business overviews (team/firm owner only), manage payment records, generate document templates, and query, add, and update contracts.'
description: 案件云(law086) AI集成。让律师通过自然语言操作案件云：查询案件列表和详情、创建案件（支持自定义案件编号）、更新案件进度/状态和案件编号、更新委托时间（接案/委案日期）、读写案件程序与案号、读写法官（承办人员）信息、读写案件自定义字段、案件结案与归档（含取消）、管理日程和办案记录（含录传票/开庭时间）、查看和更新客户信息、创建客户、查看项目信息、创建项目、查看财务记录/应收款/费用支出/收入分配/收支流水/财务统计分析与单业务财务概览（仅团队版/律所版拥有者）、收款记录管理、生成文书模板、查询合同、新增合同、更新合同。当用户说"查询案件"、"我的案件"、"创建案件"、"新建案件"、"登记案件"、"录入案件"、"更新案件状态"、"案件编号"、"自定义案件编号"、"修改案件编号"、"收费方式"、"风险代理"、"按风险代理收费"、"上诉人"、"被上诉人"、"申请执行人"、"被执行人"、"委托方属性"、"自定义字段"、"法官"、"承办法官"、"承办人"、"承办人员"、"审判长"、"接案日期"、"委案日期"、"委托时间"、"立案日期"、"案号"、"案件程序"、"审理程序"、"结案"、"案件结案"、"归档"、"案件归档"、"取消结案"、"取消归档"、"查看日程"、"创建日程"、"查看财务"、"案件云"、"帮我查案件"、"今天有什么安排"、"帮我记录"、"办案记录"、"记录一下"、"添加记录"、"创建办案记录"、"传票"、"开庭"、"开庭时间"、"开庭日期"、"查看客户"、"更新客户"、"创建客户"、"新增客户"、"查看项目"、"创建项目"、"新增项目"、"团队日程"、"应收款"、"收款"、"收款记录"、"未收款"、"待收款"、"已收款"、"逾期"、"应收款汇总"、"财务摘要"、"今年应收"、"今年收款"、"费用支出"、"支出记录"、"成本"、"待报销"、"已报销"、"收入分配"、"提成"、"律师提成"、"待分配"、"收支流水"、"流水"、"财务统计"、"财务分析"、"创收排行"、"收支趋势"、"财务概览"、"案件财务"、"审批已通过"、"查看合同"、"合同列表"、"我的合同"、"新增合同"、"创建合同"、"更新合同"、"合同信息"、"上传文件"、"上传附件"、"案件文件"、"案件附件"、"查看文件"、"下载文件"、"预览文件"时触发此技能。


---

# 案件云 Open API 集成 V2.0

通过 PAT Token 授权，用自然语言操作案件云。详细 API 文档见 [references/api-reference.md](references/api-reference.md)。

## 前置配置

1. 用户在 OA「个人设置 > AI管理」生成 PAT Token（以 `law086_pat_` 开头）
2. 将 `API_BASE_URL` 和 `PAT_TOKEN` 写入 `.env` 文件（与 SKILL.md 同级）
3. 若 Token 为占位值，提示用户替换

## 数据可见范围

- **个人空间**：本人全部数据。
- **团队/律所管理员或拥有者**：本 org 下全部数据；其中团队拥有者/管理员可修改本 org 团队成员的日程（`PUT /calendar/{id}` 不限于本人主办/协办）。
- **团队/律所普通成员**：只能看自己参与的数据。
- **律所拥有者（顶层律所 org + OWNER 角色，全所范围始终开启）**：可见/可写范围自动展开为「顶层律所 + 所有直接子团队 org」（扁平一层）。
  - **读端点**：全所可见（cases/clients/projects/finance/dashboard/search/calendar/team/records/contracts 等）。
  - **编辑端点**（PATCH/PUT/上传）：可跨子团队编辑/上传全所任意记录（保留记录自身 org_id，编辑不改归属）。
  - **新建端点**（`POST /cases`、`/clients`、`/projects`、`/calendar`、`/contracts`）：支持可选请求参数 `org_id`（hashid）把新记录归属到本所内任意子团队；不在全所集合则报错「目标组织不在本所范围」；未传默认 PAT 绑定 org。
  - 非顶层律所 owner 的 PAT（普通成员/团队管理员）跨 org 行为零变化（写端点传非自身 org 会报错「目标组织不在本所范围」；团队管理员/拥有者仍可在本 org 内管理日程）。
  - 组织结构目前仅支持扁平一层，多级团队递归为二期；跨子团队 host/assit 改派未开放（指**案件层面**主办/协办律师的改派，需到 OA 网页端；**待办层面** 团队/律所管理员或拥有者已支持创建时指定主办人，见下方"主办人指派")。⚠️ 这里不开放的**只有**主办/协办律师（我方办案人员）；**法官（OA 叫"承办人员"）不在此列**，它有独立参数 `judge_data` 可写，别混为一谈（见下方「法官/承办人员（judge_data）与委托时间（pr_time）」）。
  - **日程/待办跨子团队关联（owner 专属）**：owner 给**子团队案件**推送待办/办案记录（`POST /calendar` type=1，或 `PUT /calendar/{id}` 改关联案件）时，**可不传 `org_id`**，后端会自动把待办归属到案件所在子团队（`POST`）；`PUT` 改关联案件时记录自身 org 不变，但允许关联到全所任意子团队案件。协办人(assit)校验按**案件自身 org**（属于案件所在子团队才合法）。非 owner 维持原严格校验（关联案件必须 ∈ 自身 org），行为不变。
  - **主办人指派（管理员/拥有者）**：团队/律所管理员或拥有者（含律所顶层 OWNER 全所范围）通过 `POST /calendar` 推送待办/办案记录时，可指定**主办人**（`huser`），让被指派的员工成为待办主办并能在「我的待办」看到。主办人确定优先级：
    1. 传了 `huser`（hashid，来自 `GET /team/members`）→ 解码并校验属于目标 org 后使用
    2. 未传 `huser` 但传了 `assit` → `huser` = `assit` 解码后的第一个员工
    3. 都没传 → 回落调用者本人（`add_uid` 始终 = 调用者，记录"谁派发的"）
    - **非管理员/拥有者（普通成员）**：忽略传入的 `huser`，主办人恒为调用者本人（即使传了 `huser` 也会被丢弃）
    - **个人空间**（`org_id=0`）：主办人恒为自己，不允许指定他人
    - **派活推荐用 `huser` 精确指定主办**（与 `PUT /calendar/{id}` 行为一致）；`assit` 回归"协办"本职。管理员/拥有者派活后**不**把指派者加入 `assit`（指派者靠管理员/全所视图查看）
    - 同时传 `huser` 和 `assit` 时，`huser` 参数优先；`assit` 多人时取第一个作为兜底主办

## 更新 Skill

**更新只需 `git pull`，不要删除重装**（会丢失 `.env` 中的 PAT Token 配置）。详见 README.md。

## API 调用

```bash
python3 scripts/api.py <METHOD> <PATH> [JSON_BODY]
# 示例：
python3 scripts/api.py GET "/cases?keyword=张三&g_status=1"
python3 scripts/api.py POST /calendar '{"title":"开庭","htime":"2026-05-10 14:00","endtime":"2026-05-10 15:00","type":0}'
```


脚本自动处理认证、中文编码和响应解析。所有时间使用**北京时间 (CST, UTC+8)**。

### 响应与错误处理

| code | 含义 | 处理 |
|------|------|------|
| 0 | 成功 | 读取 data。**注意**: code 为整数，须用 `==` 宽松比较，禁止 `===` |
| 1 | 业务错误 | 展示 msg |
| 2 | Token 无效/过期 | 提示重新生成 PAT |
| 3 | 权限不足 | 提示重新生成 PAT 并勾选对应 scope |

### 校验失败处理

当返回 `code:"1"`（业务错误）时，后端 `msg` 会返回字段级、可读性强的具体原因（如 "案件类型无效，只允许 1-5"、"当事人名称不能为空"、"案由长度不能超过 64"）。处理流程：

1. 读取 `msg`，定位到出错的字段或参数
2. 按提示修正对应字段（如枚举值不在合法范围就替换为合法值、必填项缺失就补全）
3. 修正后**直接重试**，不要把原始失败原因直接抛给用户

## 端点速查

> 参数和响应字段的详细说明见 [references/api-reference.md](references/api-reference.md)。

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /dashboard | 每日概览（今日日程、案件动态、待办） |
| GET | /search?keyword= | 统一搜索（跨案件+客户+项目） |
| GET | /enums | 枚举数据字典（案件类型、状态等） |
| GET | /cases | 案件列表（keyword 按案件名/案件编号 `c_num` 模糊搜索、g_status/type 筛选；分页接口，只取首页，禁止全量翻页；每项含 `c_num` 案件编号、`anhao` 案号、`process_text` 案件程序、`pr_time` 委托时间、`cb_name` **承办人员(法官)**、`host_text` 主办律师、`custom_fields` 自定义字段值） |
| GET | /cases/{code} | 案件详情（含当事人、阶段、财务、自定义字段 custom_fields/custom_tag、审理程序 processes[] 各带 judges[] 法官与 anhao 案号） |
| GET | /cases/create-form | 案件自定义字段 schema（含字段键/类型/选项/必填；写自定义字段前先调） |
| POST | /cases | 创建案件（必填: type/privyc_data；process_code 参考 GET /enums；可选 `c_num` 自定义案件编号/anhao 案号/pr_time 委托时间/judge_data 法官/custom_fields/custom_tag/charge_data 收费方式）。⚠️ process_code/anhao 会**一并建出审理程序行**，否则 OA 的「案件程序/案号」列空白 |
| PATCH | /cases/{code} | 更新案件（`c_num` 案件编号/process_code/case_mark/anhao/degree/charge_desc/c_amount/w_fee/fee_mark/fee_subject/current_stage_id/anyou/related_process_id 指定审理程序/unit_name+unit_type/stage_text/pr_time 委托时间/judge_data 法官 replace·add·delete/custom_fields/custom_tag/privyc_data 当事人 replace·add·delete/charge_data 收费方式全量替换）⚠️ unit_name 与 unit_type 须同时提供；`c_num`、`pr_time` 不可传空；多程序案件改 anhao/受理单位须传 related_process_id |
| POST | /cases/{code}/close | 案件结案 / 取消结案（可选 j_time/ja_status/suc_amount；**显式传 null 即取消结案**）⚠️ 律所开启结案审批时不可用 |
| POST | /cases/{code}/archive | 案件归档 / 取消归档（可选 g_time/g_user/g_address；**显式传 null 即取消归档，三字段一并清空**）⚠️ 律所开启归档审批时不可用 |
| GET | /cases/{code}/stages | 案件阶段列表 |
| POST | /cases/{code}/files | 上传文件到案件（用 `api.py UPLOAD`：OSS 直传两步流，基础版 10MB / 付费版 100MB；手工 multipart 代理路径仅作兼容兜底——生产上限 10MB（应用层限制），测试环境受宿主 nginx 默认 1m 限制） |
| GET | /cases/{code}/files | 案件附件列表（支持 folder_id 筛选） |
| GET | /cases/{code}/folders | 案件文件夹列表（id/name/parent_id；上传直传目标文件夹前先查） |
| PATCH | /cases/{code}/folders/{folderId} | 重命名/移动文件夹（name / parent_id 可单传可同传；parent_id=0 移根；防环） |
| PATCH | /cases/{code}/files/{fileId} | 移动文件到文件夹（folder_id=0 移回根；存量文件归位用） |
| GET | /cases/{code}/files/{fileId}/url | 获取文件访问链接 |
| GET | /calendar | 日程/记录列表（支持 type+linkid 按案件/项目/客户筛选；分页接口，只取首页） |
| POST | /calendar | 创建日程（必填: title/htime/endtime/type；可选: huser 主办人UID(管理员/拥有者)、assit 协办人UID列表、allday 全天、remind_time 提醒时间、related_process_id+sync_trial_time 录传票/开庭） |
| PUT | /calendar/{id} | 更新日程/记录（状态、人员、时间、阶段等，统一更新入口） |
| GET | /team/members | 团队成员列表（个人空间不可用） |
| GET | /clients | 客户列表（keyword 搜索；分页接口，只取首页） |
| GET | /clients/{code} | 客户详情（含关联案件） |
| GET | /clients/create-form | 获取客户创建表单 schema |
| POST | /clients | 创建客户 |
| PATCH | /clients/{code} | 更新客户 |
| GET | /clients/{code}/contacts | 客户联系人 |
| GET | /projects | 项目列表（分页接口，只取首页） |
| GET | /projects/{code} | 项目详情（含团队、关联客户） |
| GET | /projects/create-form | 获取项目创建表单 schema |
| POST | /projects | 创建项目 |
| PATCH | /projects/{code} | 更新项目 |
| GET | /finance/orgs | 可见组织/子团队列表（仅团队/律所顶层拥有者；按团队名查财务前先调此接口反查 `org_id`） |
| GET | /finance/expenses | 费用支出列表（仅团队/律所顶层拥有者；分页只取首页 + 全量命中 `sum`；日期跨度 ≤1 年） |
| GET | /finance/expenses/{id} | 费用支出详情（仅团队/律所顶层拥有者） |
| GET | /finance/distributions | 收入分配列表（仅团队/律所顶层拥有者；按应收款分组分页只取首页 + 全量命中 `sum`；日期跨度 ≤1 年） |
| GET | /finance/fundflow | 收支流水列表（仅团队/律所顶层拥有者；合并实收+支出，分页只取首页 + 全量命中 `sum`；日期跨度 ≤1 年） |
| GET | /finance/analytics | **全量财务统计分析**（仅团队/律所顶层拥有者；一次返回汇总/占比分布 + 律师排行 + 业务排行 + 月度趋势，支持 `org_id`/`huser`/`type`/`approval_status=2`；日期跨度 ≤1 年） |
| GET | /finance/overview | 单业务财务概览（仅团队/律所顶层拥有者；必填 `linktype`+`linkid`，项目级联案件、客户级联案件+项目；日期跨度 ≤1 年） |
| GET | /finance | 财务记录（仅团队/律所顶层拥有者；分页只取首页；支持 `org_id`） |
| GET | /finance/receivables | 应收款列表（仅团队/律所顶层拥有者；全量返回，支持多维筛选及 `org_id`） |
| GET | /finance/receivables/{id} | 应收款详情（仅团队/律所顶层拥有者；含收款记录、案件/客户信息） |
| GET | /finance/receiverecord | 收款记录列表（仅团队/律所顶层拥有者；全量返回，与 OA 逻辑一致，支持 `org_id`） |
| GET | /finance/receiverecord/{id} | 收款记录详情（仅团队/律所顶层拥有者） |
| PUT | /finance/receiverecord/{id} | 更新收款记录（仅团队/律所顶层拥有者） |
| GET | /finance/summary | 财务摘要（仅团队/律所顶层拥有者；兼容简化摘要，全面分析请优先用 `GET /finance/analytics`） |
| GET | /records/{id} | 记录详情（按ID直接查单条） |
| GET | /contracts | 合同列表（keyword 模糊搜客户/项目名称，client_keyword/project_keyword 精确按客户/项目搜索，管理员支持 follow_uid） |
| POST | /contracts | 创建合同（cl_id/pr_id 至少填一个） |
| PATCH | /contracts/{code} | 更新合同（按 code 标识） |

## 关键概念

### 列表分页规则（重要）

案件 / 客户 / 项目 / 日程列表均为**分页接口**（默认每页 20 条，返回含 `total`/`last_page`/`next_page_url`）。律师与 AI 交互**永远只展示少量数据**，因此：

1. **列表查询只取第一页**（page=1），靠 `keyword`/`g_status`/`type` 等筛选把范围缩到用户关心的几条。
2. **禁止为「列出全部」「统计总数」「逐条本地匹配」而翻完所有分页**——用户看不完，纯属浪费请求（某律师 1800+ 案件被翻 90+ 页就是典型反例）。
3. 用户想要更多 → 引导其补充筛选条件（关键词、状态、类型、时间），**不要翻页**。
4. 需要判断「命中几条」用响应里的 `total` 字段，**不要靠翻页计数**。
5. 统计数量（如「我有多少在办案件」）用 `GET /dashboard` 的聚合统计，不要全量拉取后本地 count。

> **注意区分「分页接口」与「全量接口」**：财务的 `GET /finance/receivables`（应收款）、`GET /finance/receiverecord`（收款记录）和合同 `GET /contracts` 是**全量返回**（不分页，一次性返回全部命中数据，靠参数筛选范围）。本节约束**只针对分页接口**（cases/clients/projects/calendar，以及 `GET /finance`、`GET /finance/expenses`、`GET /finance/distributions`、`GET /finance/fundflow`），其中新财务分页接口均已返回命中全量的 `sum` 汇总，**禁止翻页累加**。

### 日程与办案记录的关系

日程和办案记录是同一张表（`sr_record`）的不同视图。**所有创建和更新统一走 calendar 端点**：
- `POST /calendar` — 创建日程/待办/办案记录（唯一入口）
- `PUT /calendar/{id}` — 更新任何记录（状态、人员、时间、阶段等，统一入口）
- `GET /calendar` — 查看日程和记录列表（按日期范围，或按 type+linkid 查案件/项目/客户记录）
- `GET /records/{id}` — 按ID直接查单条记录详情

### 录传票 / 开庭时间（重要）

用户说"录一张传票""XX案X月X日开庭""把开庭时间加进去"时，**不能只创建一条普通日程**——那样它不会出现在 APP「待开庭」。「待开庭」读的是**案件程序的开庭日期**（不是日程本身），必须带程序参数才能同步：

1. `GET /cases/{code}` → 在 `processes[]` 里找 `has_trial_time=1` 的程序；多个开庭类程序（一审/二审…）时**让用户指明是哪个审级**
2. 该程序 `trial_time` 已有值时，**必须先向用户确认是否覆盖**（如"该程序已有开庭日期 2026-09-10 10:00，是否覆盖为 …"）
3. `POST /calendar`：`type=1` + `linkid`=案件 id + `related_process_id`=程序 id + `htime`/`endtime`=开庭时间 + `title`（如"开庭"）+ `sync_trial_time=1`

**法庭、承办法官**等没有独立字段，写进 `title` 或 `content`。

> **「待开庭」显示条件**：开庭日期 ≥ 今天，**且案件未结案、未归档**。已结案/归档案件的传票不会出现在待开庭——这是工作台既有口径，不是故障，不要试图用其它 API 绕过。

### 用户意图 → API 映射（创建记录类）

无论用户怎么描述，**创建任何记录都调 `POST /calendar`**：

| 用户说 | 推断 | 调用 |
|--------|------|------|
| "创建日程"、"安排一下" | 不关联日程 | `POST /calendar {type:0}` |
| "帮我记录：去法院阅卷" | 需关联案件的办案记录 | 先搜案件 → `POST /calendar {type:1,linkid:...}` |
| "记录一下跟华为的沟通" | 需关联客户的联系记录 | 先搜客户 → `POST /calendar {type:3,linkid:...}` |
| "给XX项目添加工作记录" | 需关联项目的工作记录 | 先搜项目 → `POST /calendar {type:2,linkid:...}` |
| "创建办案记录" | 问用户关联哪个案件 | 确认后 → `POST /calendar {type:1,linkid:...}` |
| "录一张传票"、"XX案X月X日开庭" | 传票/开庭 → **必须同步开庭日期** | 先 `GET /cases/{code}` 取 `has_trial_time=1` 的程序（确认覆盖）→ `POST /calendar {type:1,linkid,related_process_id,sync_trial_time:1}`（见「录传票 / 开庭时间」） |

**关键规则**：只要提到具体案件/项目/客户名称，就必须搜索获取 ID 并传入 `linkid`+`type`。只有完全没提任何实体时才用 `type:0`。

### 日程关联（重要）

创建日程时**必须主动识别用户语境中的关联实体**，通过 `linkid`+`type` 建立关联。`type` 为必填字段。

**规则：只要用户提到具体的案件、项目或客户名称，就必须先搜索获取其 `id`，然后在创建日程时传入 `linkid` 和对应的 `type`。禁止在已识别到实体的情况下传 `type:0`。**

| type | 含义 | linkid 来源 |
|------|------|-------------|
| 0 | 不关联 | 无（仅在用户完全没提到任何实体时使用） |
| 1 | 案件 | `GET /cases` 返回的 `id`（hashid 字符串） |
| 2 | 项目 | `GET /projects` 返回的 `id`（hashid 字符串） |
| 3 | 客户 | `GET /clients` 返回的 `id`（hashid 字符串） |

识别优先级：案件(1) > 项目(2) > 客户(3)。`linkid` 直接使用实体返回的 `id` 字段值（hashid 字符串，如 `"J3GGbB3j"`），不要转成 int。

**示例**：用户说"江西建工案明天开庭"→ 搜索案件 → `POST /calendar '{"title":"开庭","htime":"...","endtime":"...","type":1,"linkid":"B31ewk3n"}'`

### 重名案件消歧（重要）

当 `GET /cases?keyword=X` 命中 **≥2 条**时，**必须先列出候选让用户确认选择**，取定后再 `POST /calendar` 或继续后续操作，禁止凭猜测直接关联。命中 1 条可直接进行（仍展示一句确认）。

> **命中数看 `total`、候选只取首页**：判断搜到几条案件，直接读响应里的 `total` 字段，**不要翻页去数**；候选列表只看第一页的数据即可。若首页未出现目标案件，应让用户补充更精确的关键词，而不是继续翻页。详见「列表分页规则」。

**展示格式**（利用响应中的 `org_name` 字段消歧，仅顶层律所 owner 的响应才含此字段）：

- **owner（响应含 `org_name`）**：`序号. [团队名] 案件名（案号 anhao）`
- **普通用户（响应无 `org_name`）**：`序号. 案件名（案号 anhao）`

| 场景 | 命中数 | 处理 |
|------|--------|------|
| owner 搜"张三诉李四"命中 2 条分属不同子团队 | ≥2 | 列「1. [华东团队] 张三 诉 李四（（2026）京01民初123号）」「2. [华南团队] 张三 诉 李四（（2026）粤03民终456号）」→ 用户选 1 或 2 → 再创建 |
| 普通用户搜"张三"命中 2 条（同 org） | ≥2 | 列「1. 张三 诉 李四（...）」「2. 张三 诉 王五（...）」→ 用户选择 |
| 任意用户搜"江西建工"命中 1 条 | 1 | 直接进行，展示一句确认即可 |

> **关键**：仅当响应项含 `org_name` 时才展示团队名前缀；普通用户响应没有该字段，按原行为（案件名/案号）消歧即可。

### time_cost vs htime/endtime

- **`htime`/`endtime`** = 日程起止时间（什么时候开会）
- **`time_cost`** = 实际工时（分钟），用于统计。"花费了2.5小时"→ `time_cost=150`，不是改 endtime

### 日程查询时间范围

始终用 `start_date`/`end_date`（YYYY-MM-DD），**禁用** `today`/`this_week`（服务端不准）。默认查本周。

### 财务查询指南（仅团队版/律所版顶层拥有者）

> ⚠️ **权限门槛**：**全部 `/finance*` 接口仅对团队版/律所版顶层拥有者开放**（独立团队拥有者、律所顶层拥有者）。个人空间、普通成员、管理员、财务角色、律所子团队负责人调用会返回 `code: 3`（「财务接口仅对团队版/律所版拥有者开放」），直接向用户如实转述即可，**不要引导非拥有者去 OA 勾选 `finance.read`**（OA 已对非拥有者隐藏该权限）。

**选型口诀（少调一次是一次）**：
- 看整体经营、收益、律师排行、业务排行、月度趋势 → **直接调一次 `GET /finance/analytics`**（一次返回 `summary` + `top_users` + `top_business` + `trend`；律所想只看审批已通过口径传 `approval_status=2`）。
- 看某个案件/项目/客户的收支+收益+分配全貌 → `GET /finance/overview?linktype=1&linkid=...`（项目自动汇总名下案件，客户自动汇总名下案件和项目）。
- 按子团队名称查财务（律所拥有者）→ 先 `GET /finance/orgs` 反查 `org_id`，再把 `org_id` 传入任一财务查询/分析接口；响应项的 `org_name` 标明归属团队。
- 看费用支出 / 收入分配 / 收支流水明细 → `GET /finance/expenses` / `GET /finance/distributions` / `GET /finance/fundflow`（**标准分页只取首页 + 读响应 `sum` 汇总，禁止翻页计数**；日期跨度最长 1 年）。
- 看应收款 / 收款记录明细 → `GET /finance/receivables` / `GET /finance/receiverecord`（全量返回，日期跨度最长 1 年）。

**按时间筛选**：
- 新端点（`expenses`/`distributions`/`fundflow`/`analytics`/`overview`）统一用 `start_date`/`end_date`（`YYYY-MM-DD`，最长跨度 1 年；也兼容 OA `time_range`/`distribute_date` JSON）。
- 存量 `receivables`/`receiverecord` 使用 `yd_time_range`（约定收款日期）、`ss_time_range`（实收日期）、`kp_date`（开票日期），值为 JSON `{"start":"YYYY-MM-DD","end":"YYYY-MM-DD"}`，最长跨度 1 年。

**常用筛选参数**：

| 参数 | 说明 | 适用端点 |
|------|------|---------|
| `org_id` | 组织/子团队 ID（逗号分隔 hashid，先调 `GET /finance/orgs` 获取） | 全部财务列表与分析端点 |
| `approval_status` | 律所审批口径：留空/0=全部，2=仅审批已通过（收款/开票/支出） | analytics |
| `type` | 业务类型(0全部/1案件/2项目/3客户) / 收支类型(1收入/2支出) / 分配类型 | analytics / fundflow / distributions |
| `payer` / `rstatus` | 承担方(1本人/2客户/3单位) / 报销状态(0无需/1待报销/2已报销) | expenses |
| `receivable_status` | 应收款状态: 1=全部未收回, 2=部分收回, 3=全部收回 | receivables |
| `record_status` | 收款记录状态: 1=待收款, 2=已收款 | receiverecord |
| `overdue_status` | 过期: 1=未过期, 2=已过期 | receiverecord |
| `link_keyword` | 关联资源名称搜索（案件/项目/客户） | receivables, receiverecord, expenses, distributions, fundflow |
| `linktype` | 关联类型: 1=案件, 2=项目, 3=客户 | receivables, receiverecord, expenses, distributions, fundflow, overview |
| `title` | 款项/费用名称搜索 | receivables, receiverecord, expenses, distributions, fundflow |
| `amount_ys` / `amount_ss` | 应收/实收金额范围 JSON | receivables, receiverecord |
| `amount_min` / `amount_max` | 金额区间 | expenses, distributions, fundflow |
| `sk_uid` / `uid` / `huser` | 收款人 / 支出人 / 分配律师 / 参与律师 | receivables / receiverecord, expenses, distributions, fundflow / analytics |

> **禁止使用** `year`、`status`（在 receiverecord 中无效）等不存在的参数。`receivables`/`receiverecord` 不接受 `start_date`/`end_date`；新增的 `expenses`/`distributions`/`fundflow`/`analytics`/`overview` 均支持 `start_date`/`end_date` 且最长跨度 1 年。

### 团队日程

`is_team=1` 查看团队日程（需团队版以上），`uids` 用 `/team/members` 返回的 hashid。展示用 `htime_text`/`huser_text`/`type_text` 等后端预处理好字段。

**权限**：团队拥有者/管理员也可以修改团队成员的日程（`PUT /calendar/{id}`，不限于本人主办/协办）。

### 创建流程（客户/项目）

创建客户或项目前，**必须先调 `create-form` 端点**获取完整表单 schema（含枚举选项、级联树、自定义字段等）。流程：

1. AI 调用 `GET /clients/create-form` 或 `GET /projects/create-form` 获取表单 schema
2. AI 根据 schema 将用户描述映射为正确的枚举值和分类 ID
3. AI 展示确认信息（人类可读格式），等待用户确认
4. 用户确认后，AI 调用 `POST /clients` 或 `POST /projects` 创建
5. 创建成功后返回实体编号（客户返回 `code`/`c_num`，项目返回 `pr_code`/`p_num`）

**关键**：schema 中的枚举选项和级联树由后端动态返回，AI 必须依据 schema 中的值进行映射，不能凭猜测。

### 创建流程（案件）

创建案件走**直接 POST + enums 引导**范式（案件**基础信息**不走 create-form 两步流程；自定义字段有独立的 `GET /cases/create-form`）。流程：

1. AI 调用 `GET /enums` 获取枚举字典（取 `case_type` 案件类型、`case_unit_type` 受理单位类型等）
2. AI 收集用户输入：`type`（案件类型 1-5）+ `privyc_data`（当事人，至少一个含 name）+ 其他可选字段
3. AI 按枚举值把人类可读描述（如"民事案件"）映射为数字（如 1），并把每位当事人拆成**两个独立字段**：
   - **`type`（是否我方委托方）**：`1=委托方（我方代理的当事人）`、`2=对方当事人`。**不要和原/被告画等号**——代理被告时，被告传 `type: 1`、原告传 `type: 2`！
   - **`c_type`（诉讼地位/属性）**：传中文名或代码（如 `"原告"`、`"被告"`、`"上诉人"`、`"被上诉人"`、`"申请执行人"`、`"被执行人"`、`"第三人"` 等）。**二审/再审/执行及代理被告案件务必同时传 `type` 和 `c_type`**；只传 `c_type` 不传 `type` 时，后端仅会按攻防位缺省推导（进攻方→1、防御方→2），**代理被告/被上诉人/被执行人若漏传 `type` 会错标为"对方"**。枚举表见 `references/api-reference.md` 的 `POST /cases` 一节
4. AI 展示人类可读的确认信息（案件类型、当事人列表含「委托方/对方 + 诉讼地位」、案由、审理程序等），等待用户确认
5. 用户确认后，AI 调用 `POST /cases` 创建
6. 创建成功后返回 `{ case_code, c_num, id, case_name }`
7. **若用户录入的是已结案/已归档的案件**：创建后链式补调 `POST /cases/{code}/close`（结案日期、结案状态、胜诉金额）和/或 `POST /cases/{code}/archive`（归档日期、归档人、保管地）。`POST /cases` 本身**不能**带结案/归档日期（新建的案件一律是"在办"），漏掉这一步案件会永远显示"在办"。若 close/archive 返回"该律所已开启结案/归档审批"的报错，告知用户需到 OA 端提交审批申请（需 `cases.close` / `cases.archive` 权限）

**必填**：`type`（1-5 整数）+ `privyc_data`（JSON 字符串，至少一个对象含非空 name）。

**自动生成（客户端不要传）**：`case_code`（系统生成的 16 位案件唯一标识，用于路径参数 `{code}`，不可自定义或修改）、案件名（未传 `case_name` 时优先按 `c_type` 攻防位拼"原告/上诉人 诉 被告/被上诉人"，即使代理被告也不会拼反；未传 `c_type` 时回退按 `type` 拼接，识别不出用"类型+日期"兜底）、主办律师（自动写入 related_worker = PAT 调用者）。

**案件编号（`c_num`）自定义与修改**：`c_num` 即 OA 界面的「案件编号」（最大 128 字）。**创建案件时支持自定义传入 `c_num`**，用户指定了编号就原样传给 `POST /cases`；留空（不传/空串）则由系统按组织序号自动生成。**修改已有案件编号**调 `PATCH /cases/{code}` 传 `c_num`（不可传空，更新前先向用户展示原编号 → 新编号确认）。注意区分三个字段：`c_num` = 案件编号（可自定义/修改）、`case_code` = 系统唯一标识（路径 `{code}`，不可改）、`anhao` = 法院/仲裁案号。

**批量导入（Excel/表格）常见可选字段**：`c_num`（案件编号，留空自动生成）、`pr_time`（委托时间/接案日期，不传=当天）、`process_code`（案件程序）、`anhao`（案号）、`anyou`、`case_mark`、`judge_data`（法官/承办人员）、`custom_fields`（自定义字段，如"诉请""律师建议"）、`charge_data`（收费方式）。⚠️ **案件编号、接案日期、法官、案件程序、案号在 Open API 都有原生落点**（`c_num` / `pr_time` / `judge_data` / `process_code` / `anhao`），不要去建自定义字段代替 —— 自定义字段不参与 OA 的案件编号、办理天数、统计、「承办人员」列以及「案件程序/案号」列。已存在的老案件要补录或修改这些字段，用 `PATCH /cases/{code}`（见下方「法官/承办人员（judge_data）与委托时间（pr_time）」与「案件程序 / 案号：两套存储」）。⚠️ **收费方式 `charge_data` 只给类型即可**（如"风险代理"→ `[{"charge_type":2}]`）：`pay_type`（收费类别）和金额都是可选的，**用户没给的类别/金额不要自行编造**，留空由用户在 OA 补选；同类型重提交不带 `pay_type` 会把类别清回未定。

**关键**：`type`（是否我方委托方）与 `c_type`（诉讼地位）互相独立、互不覆盖。创建或修改当事人前，务必确认**我方代理哪一方**（该方 `type=1`，对方 `type=2`）以及各自的**诉讼地位**（`c_type`）；用户纠正代理关系时，直接用 `PATCH /cases/{code}` 的 `privyc_data` 修改 `type` 即可。

### 案件自定义字段读写

律师可为案件配置自定义字段（如"争议类型""开庭日期"）。读写前**必须先调 `GET /cases/create-form`** 获取当前空间的字段定义（`dynamic_fields`：键 `cusfields_id_{hashid}`、类型、选项、必填）。

**读值**：`GET /cases` / `GET /cases/{code}` 返回 `custom_fields` 数组（每项 = 定义 + `value` 当前值，空值为 `""`）与 `custom_tag`（分类标签数组）。

**写值**：`POST /cases`（创建时）与 `PATCH /cases/{code}`（更新时）传 `custom_fields` / `custom_tag`：

```bash
# 用 create-form 返回的 key 原样回传（也接受去掉 cusfields_id_ 前缀的裸 hashid）
python3 scripts/api.py PATCH /cases/ABC123 '{"custom_fields":"{\"cusfields_id_J3GGbB3j\":\"一审\"}","custom_tag":["重点"]}'
```

**规则**：
- 值必须是字符串/数字；`multi_select` 用逗号拼接串（如 `"一审,二审"`，不是数组）；`datetime` 用 `YYYY-MM-DD`
- `select`/`multi_select` 的值必须来自 schema 的 `options`；`required` 字段创建时必须提供且非空，更新时不可传空
- 部分更新：只传要改的键，未传字段保持原值；非必填字段传 `""` 可清空
- 校验失败（字段 id 不存在 / 选项外取值 / 日期格式错误）返回中文可读报错，整单失败不落库

### 法官/承办人员（judge_data）与委托时间（pr_time）

**先分清三组容易混的字段**（"法官写不了"通常是把这三者看串了）：

| 用户口中的 | API 字段 | 读哪里 | 能否写 |
|-----------|---------|--------|--------|
| **法官 / 承办法官 / 承办人员** | `sr_judge` 表，参数 `judge_data`；列表字段 `cb_name` | 列表 `cb_name`；详情 `processes[].judges[]` | ✅ `PATCH /cases/{code}` 的 `judge_data` |
| 主办律师 / 承办律师（**我方**办案人员） | `host` / `host_text` / `host_uid` | 列表 `host_text` | ❌ 不开放（`host`/`assit` 改派需 OA 网页端） |
| 接案日期 / 委案日期 / 委托时间 | `pr_time` | 列表 & 详情的 `pr_time` | ✅ `PATCH /cases/{code}` 的 `pr_time` |

> ⚠️ **最常见误判**：在列表里看到「承办人员」列就以为是 `host_text`，查不到就说"法官没有 API 字段"。实际上 OA 案件列表的「承办人员」= `cb_name` = **法官**（法院一方），和 `host_text`（我方主办律师）完全是两回事。法官**有**落点。

**写法官**：`POST /cases` / `PATCH /cases/{code}` 传 `judge_data`（JSON 字符串或对象），必须显式给 `process_code` + `action` + `judges`：

```bash
# 先读现有程序与法官（多程序案件让用户指明审级）
python3 scripts/api.py GET /cases/ABC123      # → data.processes[].id / process_code / judges[]
# 全量替换该程序的法官（会软删该程序下原有法官，动手前先跟用户确认）
python3 scripts/api.py PATCH /cases/ABC123 '{"judge_data":{"process_code":101,"action":"replace","judges":[{"name":"张三","phone":"13800138000","job":"审判长"},{"name":"李四"}]}}'
# 只改李四的电话（不传 job → 库里原有职务保留；同名 upsert 不会重复录入）
python3 scripts/api.py PATCH /cases/ABC123 '{"judge_data":{"process_code":101,"action":"add","judges":[{"name":"李四","phone":"13900139000"}]}}'
# 删一个法官（id 来自 processes[].judges[].id）
python3 scripts/api.py PATCH /cases/ABC123 '{"judge_data":{"process_code":101,"action":"delete","judges":[{"id":"abc123"}]}}'
```

- `action`：`replace` 全量替换（**`judges` 传 `[]` = 清空该程序全部法官**）/ `add` 按姓名 upsert（同名只覆盖显式给的 `phone`/`job`）/ `delete` 按 `id` 软删
- **整个 `judge_data` 不传 / 传 `{}` 或 `[]` = 不做任何改动**（和"清空"不是一回事）
- 该程序不存在时会**自动创建**审理程序；`POST /cases` 时只能传 `replace`/`add`（传 `delete` 必然报错）
- 失败整单回滚：法官、当事人、收费方式、自定义字段与案件主表在同一个事务里，任一环节报错则全部零写入

**写委托时间（接案/委案日期）**：`PATCH /cases/{code}` 传 `pr_time`，接受 `YYYY-MM-DD` 或 `YYYY-MM-DD HH:MM:SS`：

```bash
python3 scripts/api.py PATCH /cases/ABC123 '{"pr_time":"2026-01-05"}'
```

- **不传 = 保持原值**；**不能传空**（传 `null`/`""` 报 `委托时间不能为空`，格式非法报 `委托时间格式错误，应为 YYYY-MM-DD`）
- 该字段是列表「办理天数」与案件统计的计算基准，改之前先跟用户确认；要清空只能去 OA 网页端
- `POST /cases` 的 `pr_time` 是兜底口径（不传/传空 → 当天），与 PATCH 不同

### 案件程序 / 案号：两套存储（「AI 查得到、OA 看不到」的元凶）

**「案件程序」和「案号」在系统里各有两份存储，OA 只读其中一份：**

| 界面上的列 | **权威来源**（OA 列表/详情/文书模板只读这里） | 历史遗留列（主表；`process_code` 的 migration 注释原文就是「案件程序code--废弃」） |
|---|---|---|
| 案件程序 | `sr_related_process.process_text`（审理**程序行**） | `sr_lawcase.process_code` |
| 案号 | `sr_related_process.anhao`（**程序行的**案号） | `sr_lawcase.anhao` |

**关键事实**：OA 的 `Lawcase::dealBind`（列表）和 `Lawcase::getInfoById`（详情）都会用程序行派生值**无条件覆盖**主表值。所以**案件若没有审理程序行，OA 的这两列永远是空白** —— 而 Open API / 数据库主表里却查得到，极易被误判成「列没勾选」「你看错页面了」。

**Open API 侧的保证**：

- 写入：`POST /cases` 传 `process_code`/`anhao`，或 `PATCH /cases/{code}` 传 `process_code`/`anhao`/`unit_name`+`unit_type`，都会**同步写好程序行**（同时保留主表双写）。
- 回读：`GET /cases`、`GET /cases/{code}` 的 `process_code`/`process_text`/`anhao` **以程序行为准**，只有该案件**完全没有程序行**时才回落主表遗留列。
- `process_text` 两套口径别混：**落库 / OA 显示**用入库真值（`101 → 一审`）；**API 回读**用对外枚举（`101 → 初审一审`）。

**用户说「OA 里看不到案号/案件程序」时怎么办**：

1. 先 `GET /cases/{code}` 看 `processes` 数组：
   - **是空的** → 就是本问题（该案件没有程序行）。用 `PATCH /cases/{code}` 带上 `process_code` 与 `anhao` 补一次，OA 立刻可见：
     `PATCH /cases/ABC123 '{"process_code":101,"anhao":"(2026)鄂11民初12号"}'`
   - **不为空** → 数据没问题，才轮到「OA 列表没勾选这两列（列表右上角『列设置』）」或「看的是详情页别的卡片」这类前端展示原因。
2. **不要**因为 OA 看不到就去建自定义字段代替 —— 自定义字段不参与 OA 的「案件程序/案号」列、办理天数与统计口径。

**多程序案件**（一审/二审/再审各有案号）改案号时必须指定是哪一条，否则接口会明确拒绝（不会猜「最新那条」）：

```bash
GET /cases/ABC123       # → data.processes[]: [{id, process_code, process_text, anhao, judges…}]
PATCH /cases/ABC123 '{"related_process_id":"<二审那条的 id>","anhao":"(2026)鄂11民终456号"}'
```

### 合同查询指南

合同列表接口返回**全量数据**（不分页），与客户/项目关联。

**数据权限**：
- **普通员工**：只能看到自己跟进的客户或项目关联的合同
- **管理员**：可看到组织下所有合同，支持 `follow_uid` 按跟进人筛选

**筛选参数**：

| 参数 | 说明 |
|------|------|
| `keyword` | 模糊搜索（同时匹配客户名称和项目名称），不确定是客户还是项目时使用 |
| `client_keyword` | 精确按关联客户名称搜索，用户明确提到"客户"时使用 |
| `project_keyword` | 精确按关联项目名称搜索，用户明确提到"项目"时使用 |
| `follow_uid` | 指定跟进人筛选（hashid，仅管理员可用） |

**合同状态**：1=未执行, 2=履行中, 3=已终止

**合同字段说明**：

| 字段 | 说明 |
|------|------|
| title | 合同名称 |
| amount | 合同金额（元） |
| sign_at / sign_at_text | 起始日期 |
| end_time / end_time_text | 终止日期 |
| cp_content | 合作内容 |
| status / status_text | 合作状态（1=未执行/2=履行中/3=已终止） |
| client | 关联客户（id/code/name） |
| project | 关联项目（id/pr_code/name） |
| part_a / part_b | 签约甲方/乙方 |

**新增/更新合同**：`cl_id` 和 `pr_id` 至少填一个（均为 hashid 或数字 ID），其他字段（title/amount/sign_at/end_time/status/cp_content 等）可选。

**识别用户筛选意图**（根据用户描述中的实体类型选择正确的搜索参数）：

| 用户说 | 识别的搜索对象 | 调用 |
|--------|---------------|------|
| "我的合同" / "查看合同" | 无筛选 | `GET /contracts` |
| "华为的合同" | 不确定是客户还是项目 | `GET "/contracts?keyword=华为"` |
| "客户华为的合同" | 明确是客户 | `GET "/contracts?client_keyword=华为"` |
| "XX项目的合同" | 明确是项目 | `GET "/contracts?project_keyword=XX"` |
| "张三跟进的合同" | 跟进人张三 | 先 `GET /team/members` 找张三 UID → `GET "/contracts?follow_uid=xxx"` |
| "华为的合同" | 不确定客户/项目 | `GET "/contracts?keyword=华为"` |
| "客户华为的合同" | 明确客户 | `GET "/contracts?client_keyword=华为"` |
| "XX项目的合同" | 明确项目 | `GET "/contracts?project_keyword=XX"` |
| "华为的建筑工程项目合同" | 客户+项目 | `GET "/contracts?client_keyword=华为&project_keyword=建筑工程"` |
| "履行中的合同" | 按状态 | `GET /contracts` 后按 `status=2` 过滤展示 |
| "金额大于10万的合同" | 按金额 | `GET /contracts` 后按 `amount` 过滤展示 |

**关键字无结果时的降级策略（仅管理员）**：当使用 `keyword` 模糊搜索（即用户未明确指定是客户/项目/跟进人）返回空数据时，如果当前用户是管理员，可以尝试按跟进人搜索：先 `GET /team/members` 查找姓名匹配的成员 UID，再用 `GET "/contracts?follow_uid=xxx"` 查询。如果用户已经明确指定了"客户"、"项目"或"跟进人"，则不走此降级流程，直接告知用户未找到结果。

### 案件附件管理

AI Agent 可以为案件上传文件、查看附件列表、获取文件访问链接。

**上传文件**：用 `api.py UPLOAD /cases/{code}/files <文件路径>` —— 已内置 **OSS 直传两步流**（先签发凭证再直传，文件字节不过服务器，**支持大文件：基础版 10MB / 付费版 100MB**；旧的 multipart 代理路径仅作兜底、勿首选——**生产上限 10MB**（应用层限制，nginx/PHP 均放行 ≥11MB），测试环境受宿主 nginx 默认 1m 限制（≥1M 直接 413）；「代理路径 ≈1M」是测试环境实测值，勿套用到生产）。⚠️ **上传的本地文件必须带主文件名，不能只有扩展名**（`.docx` 这类名字会被服务端拒绝）；生成临时文件时就用「内容名.扩展名」命名；用户没说目标文件夹就传根目录（folder_id=0）。可选参数：
- `folder_id`（hashid）— **上传到指定文件夹**。用户说"传到『证据材料』文件夹"时：先 `GET /cases/{code}/folders` 按名匹配拿 id，再直传；**不要传根目录（0）后让用户手动拖**。匹配不到时与用户确认名称或引导其在 OA 端建文件夹（API 不能建夹）
- `record_id`（hashid）— 关联到指定日程/办案记录，文件在日程详情中可见

**整理存量**：已上传的文件挪夹 → `PATCH /cases/{code}/files/{fileId} {"folder_id":"目标夹id"}`（`0`=移回根）；文件夹改名/移动 → `PATCH /cases/{code}/folders/{folderId}`（`{"name":"新名"}` / `{"parent_id":"目标父夹id"}` 可同传，`0`=移根）。不支持：删除文件/文件夹、创建文件夹。

**文件限制**：
- 允许的文件类型: `jpg,jpeg,bmp,png,rar,zip,7z,doc,docx,rtf,txt,xls,xlsx,pdf,mp3,m4a,ppt,pptx,eml,csv`
- 文件大小: 最大 10MB
- 文件名: 最大 128 字符
- 每日上传: 基础版 10 个/天，其他版本 100 个/天
- 超出限制时会提示"请到 OA 网页端上传"

**识别用户意图**：

| 用户说 | 推断意图 | 调用 |
|--------|----------|------|
| "上传文件到XX案" | 上传附件 | 先 `GET /cases?keyword=XX` → `POST /cases/{code}/files` |
| "给这条记录上传文件" | 关联日程上传 | 先获取 record_id → `POST /cases/{code}/files`（带 `record_id`） |
| "把文件附加到今天的日程" | 日程关联文件 | 先 `GET /calendar` 获取 record_id → `POST /cases/{code}/files`（带 `record_id`） |
| "查看案件附件" | 文件列表 | 先 `GET /cases?keyword=XX` → `GET /cases/{code}/files` |
| "下载文件" / "预览文件" | 获取文件链接 | `GET /cases/{code}/files/{fileId}/url` |

**关联日程的流程**：用户说"把XX文件附加到今天的日程"时，需先通过日程获取 `record_id`，再上传文件并传入 `record_id`。注意日程必须已关联案件（`type:1`），这样才能确定 `case_code`。

## 高危操作

- **PATCH /cases/{code}** 中变更 `c_num`（修改案件编号）、`process_code`（审理程序变更影响流程）、`current_stage_id`（切换当前阶段）、`unit_name`+`unit_type`（变更受理单位）、`pr_time`（变更委托时间/接案日期，影响办理天数与统计口径）→ 均需先向用户确认
- **PATCH /cases/{code}** 传 `judge_data`（写入/改派法官，replace 会**全量覆盖**该程序下的法官）→ 替换前先把现有法官列给用户确认，避免误删
- **POST /cases** 创建案件属写操作 → 创建前必须向用户展示案件名、当事人、类型等人类可读信息并确认
- **POST /cases/{code}/close**（结案）、**POST /cases/{code}/archive**（归档）→ 属案件状态变更，调用前必须向用户确认案件（案件名/案号）与日期
- **取消结案 / 取消归档（即显式传 `j_time: null` 或 `g_time: null`）→ 必须二次确认**。这是撤销性操作，一旦误传空值就会把已结案的案件退回在办；用户表述含糊时先问清是「要结案」还是「要取消结案」

> ⚠️ **传参禁忌（结案/归档专属）**：结案/归档端点的参数是**三态**的 —— 不传 = 不动该字段，传 `null`/`""` = **清空该字段**。只想改结案状态或胜诉金额时，**不要传 `j_time` 键**，否则等于取消结案。不要用空字符串"占位"。
>
> ⚠️ **别把三态套路套到 `pr_time` / `c_num` 上**：`PATCH /cases/{code}` 的 `pr_time` 与 `c_num` 均为**两态**参数 —— 不传 = 不动，一旦传了就必须是合法非空值；传 `null`/`""` 会直接报错（`委托时间不能为空` / `案件编号不能为空`）。二者均不允许被 API 清空，要清空请去 OA 网页端。
>
> ⚠️ **审批门控**：案件所属律所若开启了结案/归档审批，这两个端点会被拒绝。此时**不要重试、不要改用其它端点绕过**，直接把后端返回的中文提示转述给用户，引导其到 OA 网页端提交审批申请。

## 不支持的操作

当前 Open API **不支持删除类操作**（删除案件、删除日程、删除客户、删除项目等），也没有对应端点。当用户提出删除需求，或请求的业务场景没有相应的 API 端点时，直接回复：

> 该操作暂不支持在 AI 助手中完成，请在 OA 网页端或 APP 中进行相应操作。

不要尝试调用不存在的端点，也不要模拟删除行为。

> **注意区分**：「取消结案 / 取消归档」**不属于**删除类操作，它们**有**对应端点（`POST /cases/{code}/close` 传 `j_time: null`、`POST /cases/{code}/archive` 传 `g_time: null`）。删除类指的是删除案件/日程/客户/项目本身。

### 律所开启审批时的替代路径

若律所已开启**结案审批**或**归档审批**，对应端点会被后端拒绝（含明确中文报错）。此时**没有 AI 侧替代端点**，正确做法是把报错转述给用户：

> 该律所已开启结案审批（或归档审批），此类操作需在案件云 OA 网页端提交申请并走审批流程，AI 助手无法代为完成。

**禁止**改用 `PATCH /cases/{code}` 或其它端点变相修改结案/归档字段 —— 那些字段不在任何更新白名单内（传了也会被忽略），且属于绕过审批。

## 使用示例

| 用户说 | 推断意图 | 脚本调用 |
|--------|----------|----------|
| "查询我的案件" | 案件列表 | `GET /cases`（只取首页 20 条，引导用户给关键词/状态/类型缩小范围；禁止全量翻页。统计数量改用 `GET /dashboard`） |
| "张三案件进度" | 搜索案件 | `GET "/cases?keyword=张三"` |
| "在办案件" | 筛选状态 | `GET "/cases?g_status=1"`（只取首页，命中数看 total） |
| "创建案件：张三诉李四，民事借款纠纷（我方代理原告）" | 创建案件（代理原告） | `GET /enums` → 收集 type/当事人 → 确认 → `POST /cases '{"type":1,"privyc_data":"[{\"name\":\"张三\",\"type\":1,\"c_type\":\"原告\"},{\"name\":\"李四\",\"type\":2,\"c_type\":\"被告\"}]","anyou":"借款纠纷"}'` |
| "新建一个民事案件，编号设为 AJ-2026-001，张三诉李四" | 创建案件（自定义编号） | `GET /enums` → 确认 → `POST /cases '{"type":1,"c_num":"AJ-2026-001","privyc_data":"[{\"name\":\"张三\",\"type\":1,\"c_type\":\"原告\"},{\"name\":\"李四\",\"type\":2,\"c_type\":\"被告\"}]"}'`（留空 `c_num` 则自动生成） |
| "把案件ABC123的案件编号改成 LS-2026-088" | 修改案件编号 | 确认原编号 → 新编号 → `PATCH /cases/ABC123 '{"c_num":"LS-2026-088"}'`（不可传空） |
| "查一下编号 LS-2026-088 的案件" | 按案件编号搜索 | `GET "/cases?keyword=LS-2026-088"`（列表同时匹配案件名与 `c_num`，返回项含 `c_num` 与 `case_code`） |
| "新建一个民事案件，原告稀庆峰，被告俞越，我方代理被告" | 创建案件（代理被告） | `GET /enums` → 确认 → `POST /cases '{"type":1,"privyc_data":"[{\"name\":\"稀庆峰\",\"type\":2,\"c_type\":\"原告\"},{\"name\":\"俞越\",\"type\":1,\"c_type\":\"被告\"}]"}'`（被告传 `type:1`，案件名仍自动拼「稀庆峰 诉 俞越」） |
| "登记一个刑事案件" | 创建案件（仅一方） | `GET /enums` → 收集当事人 → 确认 → `POST /cases '{"type":4,"privyc_data":"[{\"name\":\"某某\",\"type\":1,\"c_type\":\"被告人\"}]"}'` |
| "案件ABC123详情" | 案件详情 | `GET /cases/ABC123` |
| "案件ABC123的自定义字段有哪些/当前值是什么" | 读自定义字段 | `GET /cases/ABC123`（读 `custom_fields` 数组；定义不明先 `GET /cases/create-form`） |
| "把案件ABC123的争议类型改成一审" | 写自定义字段 | `GET /cases/create-form` 取字段 key → `PATCH /cases/ABC123 '{"custom_fields":"{\"cusfields_id_xxx\":\"一审\"}"}'`（值须来自 options） |
| "把案件ABC123的受理单位改成海淀法院" | 更新受理单位 | `PATCH /cases/ABC123 '{"unit_name":"海淀法院","unit_type":1}'`（unit_name+unit_type 须同时传） |
| "给案件ABC123加一个阶段：质证" | 新增当前阶段 | `PATCH /cases/ABC123 '{"stage_text":"质证"}'` |
| "案件ABC123的接案日期是2026-01-05" / "委案日期改成1月5日" | 更新委托时间 | `PATCH /cases/ABC123 '{"pr_time":"2026-01-05"}'`（不传=不动，**不可传空**） |
| "案件ABC123的法官是张三、李四" / "承办法官改成张三" | 写法官（承办人员） | 先 `GET /cases/ABC123` 取 `processes[].process_code`（多程序先问用户审级）→ `PATCH /cases/ABC123 '{"judge_data":{"process_code":101,"action":"replace","judges":[{"name":"张三"},{"name":"李四"}]}}'`（replace 全量覆盖，动手前先确认） |
| "案件ABC123的法官是谁" | 读法官 | 列表看 `cb_name`；要精确到审级用 `GET /cases/ABC123` 的 `processes[].judges[]`（**不要看 `host_text`**，那是主办律师） |
| "案件ABC123的案号是(2026)鄂11民初12号" / "案件程序改成初审一审" | 写案号/案件程序 | `PATCH /cases/ABC123 '{"process_code":101,"anhao":"(2026)鄂11民初12号"}'`（会自动建/更新审理程序行，OA 才看得到）。多程序案件须带 `related_process_id` |
| "为什么 OA 里看不到案号/案件程序" | 排查两套存储 | 先 `GET /cases/ABC123` 看 `processes`：为空 → 该案没有程序行（用上面的 PATCH 补）；不为空 → 才去查 OA 列表「列设置」是否勾选了这两列 |
| "帮我记录：去法院阅卷" | 添加办案记录 | `POST /calendar '{title,htime,endtime,type:1,linkid:case_id}'` |
| "今天有什么安排" | 今日日程 | `GET "/calendar?start_date=今天&end_date=今天"` |
| "创建明天下午2点的日程" | 创建日程 | `POST /calendar '{title,htime,endtime,type:0}'` |
| "明天约小康米开会" | 关联客户日程 | 先 `GET "/clients?keyword=小康米"` → `POST /calendar '{...,linkid:id,type:3}'` |
| "明天和同事一起开庭" | 带协办人日程 | 先 `GET /team/members` 获取 UID → `POST /calendar '{...,assit:"uid1,uid2"}'` |
| "把这件事派给张三负责" / "让张三主办明天的开庭" | 管理员/拥有者派活（指定主办） | 先 `GET /team/members` 取张三 UID → `POST /calendar '{...,huser:"张三uid"}'`（管理员/拥有者，详见「主办人指派规则」） |
| "张三主办、李四协办这个待办" | 管理员/拥有者派活（主办+协办） | 先 `GET /team/members` 取 UID → `POST /calendar '{...,huser:"张三uid",assit:"李四uid"}'` |
| "帮小米案加开庭日程" | 关联案件日程 | 先 `GET "/cases?keyword=小米"` → `POST /calendar '{...,linkid:id,type:1}'` |
| "记录一下跟华为的沟通" | 客户联系记录 | 先 `GET "/clients?keyword=华为"` → `POST /calendar '{title:"与华为沟通",...,type:3,linkid:client_id}'` |
| "给XX项目添加工作记录" | 项目工作记录 | 先 `GET "/projects?keyword=XX"` → `POST /calendar '{...,type:2,linkid:project_id}'` |
| "日程花费了2.5小时" | 记录工时 | `PUT /calendar/{id} '{"time_cost":150}'` |
| "把记录标记为已办" | 更新记录 | `PUT /calendar/{id} '{"hstatus":1}'` |
| "更新客户类型为签约" | 更新客户 | `PATCH /clients/{code} '{"type":1}'` |
| "帮我创建客户张三，个人，电话138xxxx" | 创建客户 | `GET /clients/create-form` → 确认 → `POST /clients '{name,mark,contact,...}'` |
| "创建一个单位客户华为" | 创建客户 | `GET /clients/create-form` → 确认 → `POST /clients '{name:"华为",mark:1,...}'` |
| "新建一个项目xxx，合同纠纷，预算5万" | 创建项目 | `GET /projects/create-form` → 确认 → `POST /projects '{pr_name,pr_type,pr_status,funding,...}'` |
| "团队日程" | 团队视图 | `GET "/calendar?is_team=1&start_date=...&end_date=..."` |
| "查询今年应收款" | 应收款列表（按日期） | `GET "/finance/receivables?ss_time_range={\"start\":\"2026-01-01\",\"end\":\"2026-12-31\"}"` |
| "未收回的应收款" | 筛选未收回 | `GET "/finance/receivables?receivable_status=1"` |
| "XX案件的应收款" | 按案件名称搜 | `GET "/finance/receivables?link_keyword=XX"` |
| "应收款汇总" | 财务摘要 | `GET /finance/summary` |
| "今年收款情况" / "今年团队财务怎么样、谁创收最多" | 全量财务统计分析 | `GET "/finance/analytics?start_date=2026-01-01&end_date=2026-12-31"`（一次返回汇总+趋势+排行；仅审批已通过加 `&approval_status=2`） |
| "查一下华东团队今年支出和流水" | 按子团队查财务 | 先 `GET /finance/orgs` 取华东团队 `org_id` → `GET "/finance/fundflow?org_id=xxx&start_date=2026-01-01&end_date=2026-12-31"` |
| "查一下待报销的费用支出" | 费用支出筛选 | `GET "/finance/expenses?rstatus=1"`（分页取首页，总金额看 `sum`） |
| "今年收入分配情况 / 还有多少待分配" | 收入分配查询 | `GET "/finance/distributions?start_date=2026-01-01&end_date=2026-12-31"`（看 `sum.n_distribute_amount`） |
| "XX案件整体财务情况怎么样" | 单业务财务概览 | 先 `GET "/cases?keyword=XX"` 取 `id` → `GET "/finance/overview?linktype=1&linkid=xxx"` |
| "收款记录" | 收款记录列表 | `GET /finance/receiverecord` |
| "待收款记录" | 筛选待收款 | `GET "/finance/receiverecord?record_status=1"` |
| "已逾期的收款" | 筛选已过期 | `GET "/finance/receiverecord?overdue_status=2"` |
| "案件云" | 每日概览 | `GET /dashboard` |
| "查看合同" / "我的合同" | 合同列表 | `GET /contracts` |
| "华为的合同" | 不确定是客户/项目/跟进人 | `GET "/contracts?keyword=华为"` |
| "客户华为的合同" | 按客户名搜 | `GET "/contracts?client_keyword=华为"` |
| "XX项目的合同" | 按项目名搜 | `GET "/contracts?project_keyword=XX"` |
| "张三跟进的合同" | 按跟进人筛 | 先 `GET /team/members` 找张三 UID → `GET "/contracts?follow_uid=xxx"` |
| "新增合同：法律服务合同，客户华为" | 创建合同 | 先 `GET "/clients?keyword=华为"` → `POST /contracts '{"title":"法律服务合同","cl_id":"xxx"}'` |
| "更新合同状态为已终止" | 更新合同 | `PATCH /contracts/{code} '{"status":3}'` |
| "查看案件附件" | 案件文件列表 | `GET /cases/{code}/files` |
| "上传文件到XX案" | 上传附件 | 先搜索案件 → `POST /cases/{code}/files` (multipart) |
| "把文件附加到这条记录" | 关联日程上传 | 获取 record_id → `POST /cases/{code}/files`（带 record_id） |
| "下载文件" / "预览文件" | 获取文件链接 | `GET /cases/{code}/files/{fileId}/url` |
| "把XX案件结案" | 结案 | 先确认案件与结案日期 → `POST /cases/{code}/close '{"j_time":"2026-09-21"}'`（需 `cases.close`） |
| "按风险代理收费，比例8%，基础费1万" | 收费方式 | `POST /cases` / `PATCH /cases/{code}` 带 `charge_data: [{"charge_type":2,"pay_type":4,"rate":8,"risk_rate_type":1,"fixed_amount":10000}]`（全量替换，改收费方式同理） |
| "查一下这个案子的收费方式" | 收费明细 | `GET /cases/{code}` 读 `charges[]`（charge_type_text/pay_type_text/金额） |
| "录入一个已结案的案件" | 创建+结案 | 先 `POST /cases` 创建 → 再 `POST /cases/{code}/close '{"j_time":"...","ja_status":...}'` 补结案（**漏第二步案件会停在"在办"**） |
| "录入二审案件：我方代理上诉人李凯达，对方被上诉人展创未来" | 二审案（代理上诉方） | `POST /cases '{"type":1,"privyc_data":"[{\"name\":\"李凯达\",\"type\":1,\"c_type\":\"上诉人\"},{\"name\":\"展创未来\",\"type\":2,\"c_type\":\"被上诉人\"}]"}'`（**不传 c_type 会显示成原告/被告**） |
| "录入二审案件：我方代理被上诉人展创未来，上诉人李凯达" | 二审案（代理被上诉方） | `POST /cases '{"type":1,"privyc_data":"[{\"name\":\"展创未来\",\"type\":1,\"c_type\":\"被上诉人\"},{\"name\":\"李凯达\",\"type\":2,\"c_type\":\"上诉人\"}]"}'`（**代理防御方必须显式传 `type:1`**） |
| "录入执行案件" | 执行案 | 同上，`c_type` 用 `申请执行人` / `被执行人`，我方代理的一方传 `type:1`、对方传 `type:2` |
| "把XX案的原告改成上诉人" | 改当事人诉讼地位 | `PATCH /cases/{code} '{"privyc_data":{"action":"add","privyc":[{"name":"XX","c_type":"上诉人"}]}}'`（同名原地更新，只改 `c_type` 不动原有 `type`）；多人全换用 `action:replace` |
| "把XX案改成我方代理被告俞越（原告稀庆峰改为对方）" | 修正委托方/对方 | `PATCH /cases/{code} '{"privyc_data":{"action":"add","privyc":[{"name":"俞越","type":1},{"name":"稀庆峰","type":2}]}}'`（同名原地更新，只改 `type` 不动原有 `c_type`） |
| "XX案达成诉求，胜诉金额10万" | 结案+结果 | `POST /cases/{code}/close '{"j_time":"...","ja_status":1,"suc_amount":100000}'` |
| "取消XX案的结案" | 取消结案 | **先二次确认** → `POST /cases/{code}/close '{"j_time":null}'` |
| "把XX案件归档" | 归档 | 先确认案件与归档日期 → `POST /cases/{code}/archive '{"g_time":"2026-09-21"}'`（需 `cases.archive`） |
| "取消归档" | 取消归档 | **先二次确认** → `POST /cases/{code}/archive '{"g_time":null}'`（三字段一并清空） |
| "录一张传票，XX案10月8日9点开庭" | 传票/开庭 | `GET /cases/{code}` 取 `has_trial_time=1` 的程序（有 `trial_time` 先确认覆盖）→ `POST /calendar '{"type":1,"linkid":"...","related_process_id":"...","htime":"2026-10-08 09:00","endtime":"...","title":"开庭","sync_trial_time":1}'`（**漏 sync_trial_time 则 APP 待开庭不显示**） |
