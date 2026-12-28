# 游玩 APP · Agent V1 设计总结

> 版本：v0.1  
> 日期：2026-12-28  
> 依据：用户提供的原始「游玩APP.pdf」智能体流程图  
> 状态：当前讨论基线。标记 **[待确认]** 的为尚未最终拍板项。

---

## 0. 一句话定义

一个以 **卡片** 为内容承载、以 **语音/文字** 为入口的游玩 Agent App：V1 严格按原 PDF 的 7 个意图分支实现，通过 **Skill + MCP** 调用外部能力，完成一次“出游规划 → 确认 → 保存 → 进入出游工作流”的闭环。

## 1. 本期范围与边界

### 1.1 本期做

- 原 PDF 的 7 个意图：闲聊、日常发布、美团接入、出游规划、导航接入、人工通达、无法识别提示补充
- 意图识别与多轮会话状态
- 出游规划子流程：用户画像收集 → 出游方案推荐 → 用户确认 → 保存方案 → 进入出游工作流
- 高德 MCP、美团 MCP/Skill 适配层
- 首页推荐卡片（本期为运营/规则精选，非算法推荐、非 UGC）
- 文字 + 语音输入，结果以卡片/方案展示
- 方案保存、转人工工单、最小日常发布
- MCP mock 模式，便于在授权/Key 未到位时先完成开发

### 1.2 本期不做

- 独立推荐算法、无限信息流
- UGC 图文/视频发布、评论社区、创作者体系
- 真实预订、支付、核销、退款
- 商场/商户后台、商场楼层与排队数据
- 多城市、多日游、旅居
- 老年人专属模式（可作为后续模式扩展）
- 正式《SKILL.md》技能包、动态技能市场

### 1.3 已确定的设计原则

1. **Agent 能力以原 PDF 为准**：不因为 UI 或内容推荐而新增顶层意图。
2. **Skill 分层**：领域能力 = Skill；单个动作 = Action/Tool；外部服务 = MCP 适配器。
3. **V1 不引入正式 Skill 框架**：用 Python 模块 + `manifest` 实现，后续可导出为 Claude/DSH 的 `SKILL.md`。
4. **LLM 负责理解、选择、解释；代码负责时间、距离、营业、预算、确认与状态校验。**
5. **写操作必须二次确认**：订座、点咖啡、订酒店、排队取号不能由模型一句话直接执行。
6. **数据不造假**：营业时间、价格、路线、库存来自工具或数据库；来源和更新时间可展示。

### 1.4 待确认

- **[待确认]** “日常发布”分支：保留最小版，还是本期完全砍掉？
- **[待确认]** “出游工作流”：V1 是否就按“方案详情/执行入口页”定义？
- **[待确认]** 美团是否有可用的官方 MCP/Skill 权限；没有则 V1 先 mock。
- **[待确认]** 首发城市与示例数据来源。
- **[待确认]** 首页推荐卡片是否只做运营/规则精选（本期默认）；若要独立推荐算法需另排。

## 2. 产品与交互

### 2.1 页面结构

| 页面 | 内容 |
|---|---|
| 首页 | 首页推荐卡片区；搜索/语音入口；AI 对话入口 |
| 卡片详情 | 卡片信息、来源、更新时间、加入计划/导航/外部链接 |
| 对话页 | 文字/语音输入；流式输出；结果卡片；方案确认操作 |
| 方案页 | 我的方案列表；方案详情；时间轴、预算、备选、导航链接 |
| 我的 | 我的方案、我的发布（最小版）、转人工记录 |

> V1 首页的内容推荐是“运营/规则精选卡片”，不是 UGC 内容流；对话不是首页主体，而是悬浮入口或二级入口。

### 2.2 卡片类型

| 卡片 | 用途 |
|---|---|
| 方案卡 | 出游方案摘要，可确认/修改/进入方案页 |
| 商家卡 | 美团商户/餐厅/酒店/活动 |
| 路线卡 | 起点终点、耗时、距离、导航按钮 |
| 活动/地点卡 | 首页推荐内容、POI 信息 |
| 确认卡 | 写操作前的确认、取消、补充信息 |
| 追问卡 | 画像收集、无法识别、槽位缺失 |
| 发布卡 | 最小日常发布记录 |

每张卡片统一提供：位置、时间、价格/预算、适合同行人、可执行动作、来源、更新时间。

### 2.3 语音

- 入口：首页/对话页的“按住说话”，不做全天候监听。
- 流程：录音 → `/api/asr` → 文本 → 走同一套 Agent 管线。
- 输出：短文本 + 卡片；必要时 TTS 播报方案摘要。
- 失败回退：ASR 失败时提示改用文字输入。
- 多轮：语音识别文本进入会话状态，支持“改口”“取消”“确认”。
- 写操作确认：语音下单类请求必须回读并二次确认，或引导用户点击确认卡。

## 3. Agent 设计

### 3.1 顶层流程

```mermaid
flowchart LR
    A[接受请求] --> B[意图识别]
    B --> C[闲聊]
    B --> D[日常发布]
    B --> E[美团 Skill]
    B --> F[出游规划 Skill]
    F --> F1[用户画像收集]
    F1 --> F2[出游方案推荐]
    F2 --> F3{用户确认}
    F3 -->|确认| F4[保存方案]
    F4 --> F5[进入出游工作流]
    F3 -->|修改| F2
    F3 -->|取消| F6[结束]
    B --> G[导航 Skill]
    B --> H[人工通达]
    B --> I[无法识别 / 追问补充]
```

### 3.2 意图路由

输出结构化结果，例如：

```json
{
  "intent": "travel_plan",
  "confidence": 0.91,
  "slots": {
    "city": "杭州",
    "days": 2,
    "party": "情侣",
    "budget": 1500
  }
}
```

- 高置信度：直接进入对应 Skill。
- 低置信度/缺失关键槽位：进入追问流程。
- 无法识别：提示补充，最多 2 次；仍无法识别则转人工。
- 顶层 7 类固定枚举，不使用自由文本标签。

### 3.3 出游规划子流程

1. **用户画像收集**
   - 起始地、目的地、时间/天数、人数/同行人、预算、兴趣、节奏。
   - 只问缺失字段；可在会话内记住，后续复述。
2. **出游方案推荐**
   - 生成 1–3 个候选方案。
   - 方案结构化保存，不把整段自然语言当数据。
3. **用户确认**
   - `确认` → 保存方案，状态改为 `confirmed/saved`
   - `修改` → 记录修改要求，回到方案推荐；建议设置修改上限，超限转人工
   - `取消` → 结束，不保存
4. **保存方案**
   - 持久化到 `plans` 表，生成 `plan_id`。
5. **进入出游工作流**
   - V1 定义为方案详情页：时间轴、预算、地图/导航链接、备选方案。
   - 预订、支付、核销、行中提醒等不在此版本实现。

方案 Schema 示例：

```json
{
  "plan_id": "plan_xxx",
  "title": "杭州周末两日游",
  "summary": "...",
  "days": [
    {
      "date": "2026-12-29",
      "items": [
        {
          "time": "09:00",
          "title": "西湖",
          "type": "attraction",
          "duration_min": 120,
          "reason": "..."
        }
      ],
      "transport": []
    }
  ],
  "budget": 1500,
  "status": "draft"
}
```

### 3.4 工程兜底

- 工具超时/失败：给用户可理解提示；查询类可重试，写操作不自动重复提交。
- 会话状态：保存 `active_skill`、`active_action`、`pending_action`、`slots`、`plan_id`。
- 人工转接：保留完整会话摘要和用户当前目标。
- 日志：记录意图、路由、Skill、Action、耗时、token、结果状态。

## 4. Skill 设计

### 4.1 三层结构

| 层 | 说明 | 示例 |
|---|---|---|
| Skill | 领域能力包，负责入口、槽位、策略、动作路由 | 导航 Skill、美团 Skill、出游规划 Skill |
| Action/Tool | 单次原子操作，有输入/输出 Schema | `plan_route`、`reserve_table`、`order_coffee` |
| MCP 适配器 | 连接外部服务的工具提供方 | 高德 MCP、美团 MCP/Skill |

Skill **不是** MCP 的同义词；Skill 负责“怎么做”，MCP 提供“能做什么”。

### 4.2 技能清单

| Skill/模块 | 类型 | 说明 |
|---|---|---|
| `chat` | 单动作技能 | 闲聊，不调用业务工具 |
| `daily_post` | 单动作技能 | 最小日常发布（**[待确认]** 是否保留） |
| `meituan` | 领域技能 | 找店、商家详情、订座、排队、点咖啡、订酒店、订单查询 |
| `travel_plan` | 工作流技能 | 画像、推荐、确认、保存、进入工作流；可调用导航/美团动作 |
| `navigation` | 领域技能 | 地点搜索、路线规划、天气、打开导航 |
| `handoff` | 单动作技能 | 创建转人工工单并通知 |
| `clarify` | 单动作处理器 | 追问补充、无法识别兜底 |

`intent_router` 不是 Skill；顶层路由入口负责把请求分发给以上模块。

### 4.3 Manifest 示例

**导航 Skill**

```yaml
name: navigation
description: 路线规划、地点搜索与导航
actions:
  plan_route:        { side_effect: false }
  search_poi:        { side_effect: false }
  get_weather:       { side_effect: false }
  open_navigation:   { side_effect: false, opens_external_app: true }
```

**美团 Skill**

```yaml
name: meituan
description: 美团本地生活与酒旅能力
actions:
  search_merchants:    { side_effect: false }
  get_merchant_detail: { side_effect: false }
  list_deals:          { side_effect: false }
  reserve_table:       { side_effect: true, confirm: true }
  queue_ticket:        { side_effect: true, confirm: true }
  order_coffee:        { side_effect: true, confirm: true, payment: true }
  book_hotel:          { side_effect: true, confirm: true, payment: true }
  get_order_status:    { side_effect: false }
```

### 4.4 动作路由与安全

- 顶层：7 个意图 → Skill。
- Skill 内：根据用户表达选择 Action，并收集缺失槽位。
- 写操作：展示确认卡 → 用户点击确认 → 调用；模型不能直接绕过 UI 确认。
- 幂等：`idempotency_key = session_id + action + slots_hash`，重复请求返回已有结果。
- 订单类动作：保存外部订单号、状态、轮询/查询方法。
- 高风险动作：未登录、未授权、未绑定支付方式时不允许执行。
- 导航“开始导航”：V1 只返回高德深链/唤端链接，不控制手机导航。

## 5. 技术架构

### 5.1 技术栈

| 层 | 选型 |
|---|---|
| 前端 | Vue 3 + Vite + TypeScript + Pinia + Vue Router + Vant，先做 PWA |
| 后端 | FastAPI + SQLModel + SQLite（后续可换 Postgres） |
| Agent | LangGraph（或自写状态机） |
| 模型 | DeepSeek / 通义千问 / OpenAI 兼容接口 |
| 工具协议 | MCP（高德、美团），自建 mock 适配器 |
| 语音 | MediaRecorder + ASR（云端）；TTS 可先用浏览器播报 |
| 流式 | SSE |
| 部署 | Docker Compose，本地 → 云服务器；PWA 入口 |

### 5.2 架构图

```mermaid
flowchart TB
    V[Vue 3 PWA：首页/对话/方案] -->|HTTP / SSE| F[FastAPI]
    V -->|音频| ASR[ASR 服务]
    F --> A[Agent / LangGraph]
    A --> R[Router]
    R --> S1[Skill：导航]
    R --> S2[Skill：美团]
    R --> S3[Skill：出游规划]
    R --> S4[chat / daily_post / handoff / clarify]
    S1 --> T1[MCP：高德]
    S2 --> T2[MCP：美团]
    S3 --> T1
    S3 --> T2
    A --> DB[(SQLite：会话/方案/日志)]
```

### 5.3 MCP 策略

- **高德**：官方 MCP Server 接入；路线、POI、天气、地理编码、导航深链。
- **美团**：官方 AI Hub / 旅行助手 Skill / MCP 适配；未拿到权限前使用 mock fixture。
- **统一要求**：响应超时、错误码、来源标记；写操作不得静默重试。
- **不抓取**：小红书/美团页面内容不使用爬虫；本期内容推荐卡由运营/示例数据提供，后续若接入内容源需合规授权。

### 5.4 API 草案

```text
POST /api/sessions
GET  /api/sessions/{id}
POST /api/sessions/{id}/messages       # 文本/语音转写后的消息，SSE 可选
POST /api/asr                          # 音频 → 文本
POST /api/plans/{id}/actions           # confirm / modify / cancel / start
GET  /api/plans
GET  /api/plans/{id}
POST /api/handoff
POST /api/posts                        # 最小日常发布
GET  /api/feed                         # 首页推荐卡片
```

### 5.5 数据模型草案

| 表 | 关键字段 |
|---|---|
| `sessions` | id, user_id, active_skill, active_action, state_json, created_at |
| `messages` | id, session_id, role, content, content_type, payload_json, created_at |
| `plans` | id, session_id, title, summary, days_json, budget, status, created_at, confirmed_at |
| `feed_cards` | id, type, title, city, tags_json, payload_json, source, updated_at |
| `handoff_tickets` | id, session_id, summary, status, created_at, notified_at |
| `daily_posts` | id, session_id, content_text, media_json, visibility, created_at |
| `action_logs` | id, session_id, skill, action, request_json, response_json, status, idempotency_key, latency_ms |

### 5.6 Mock 模式

- `MCP_MODE=mock|live` 配置切换。
- mock 也要保持与真实 MCP 相同的 tool 名称、输入输出 Schema。
- 这样可以在没有美团授权/地图 Key 时先完成前端、路由、状态机和卡片渲染。

## 6. 内容推荐 V1

- 首页卡片推荐是 **UI/内容层**，不改变 Agent 的 7 个意图。
- 数据来源：运营精选、示例数据、后续的合作/官方数据。
- 排序：先按城市、时间、位置、标签做规则筛选；不做个性化推荐算法。
- 卡片点击后：查看详情 → 加入计划/发起对话 → 可进入出游规划或直接调用导航/美团 Skill。
- “日常发布”最小版：生成一段文案，保存到“我的发布”；不做视频、不公开推荐、不做社区。

## 7. 开发里程碑

| 阶段 | 内容 | 估算 |
|---|---|---|
| M0 | 冻结范围和 Schema；准备 30–50 条测试语料；申请模型/高德/美团 Key | 1–2 天 |
| M1 | Vue PWA 骨架、首页推荐卡、对话/语音入口、FastAPI、SSE、意图识别、chat/clarify | 3–4 天 |
| M2 | 出游规划状态机、画像收集、方案卡、确认/修改/取消、保存、方案详情页 | 4–5 天 |
| M3 | 导航 Skill + 高德 MCP；美团 Skill + MCP 适配/mock；动作路由 | 3–4 天 |
| M4 | 语音 ASR/TTS 接入、人工工单、最小日常发布 | 2–3 天 |
| M5 | 端到端测试、异常兜底、Docker 部署、种子用户验证 | 2–3 天 |

合计约 **15–20 人日**，不含等待美团授权的时间。全职约 3–4 周；业余时间约 6–8 周。

## 8. 验收标准

1. 7 类意图在 50 条真实用户语料上路由正确率 ≥ 90%。
2. 出游规划可完成一次全流程：画像收集 → 推荐 → 确认 → 保存 → 进入方案详情。
3. 高德路线/导航链接可用；美团查询可用，或明确走 mock 并提示未接入。
4. 无法识别最多追问 2 次，仍失败可转人工。
5. 语音可完成一次“按住说话 → 生成结果”，失败自动回退文字。
6. 写操作必须经过确认卡；重复提交不会产生重复订单/重复订座。
7. 所有工具调用有日志，耗时和失败原因可查。
8. 没有 Key 的环境仍可通过 mock 演示主要流程。

## 9. 后续迭代（不在 V1）

- 独立内容推荐算法 / 个性化信息流
- UGC 图文与视频发布、社区、创作者体系
- 真实预订、支付、核销、退款、行中提醒
- 商场/商圈商户后台、楼层与排队数据
- 多城市、多日游、旅居
- 老年人/亲子等专属模式
- 标准 `SKILL.md` 技能包和动态技能市场

## 10. 下一步

1. 确认第 1.4 节的待确认项。
2. 先做 M0 + M1 的最小可运行骨架：Vue 页面 + FastAPI + LangGraph 路由 + mock MCP + 卡片 Schema。
3. M1 跑通后，再细化 `travel_plan` 的槽位、方案 Schema 和各 Action 的真实工具映射。
