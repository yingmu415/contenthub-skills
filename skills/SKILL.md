---
name: contenthub-skills
description: Content Hub 内容营销助手 — 搜索内容、查看分析数据、浏览选题、管理账号、搜索知识库、监控系统状态
version: 1.0.0
---

# Content Hub — 内容营销助手

通过 Agent API Gateway 调用 Content Hub 接口，提供内容搜索、数据分析、选题浏览、账号管理、知识库检索等能力。

## 支持的能力

| 能力 | 说明 | 用户示例 | 详细说明 |
|------|------|----------|----------|
| 内容搜索 | 搜索/列出内容，查看详情 | "最近生成了哪些内容" "看看这篇草稿" | `contents.md` |
| 数据分析 | 大盘概览、内容表现排行 | "这个月数据怎么样" "哪篇内容表现最好" | `analytics.md` |
| 选题浏览 | 选题候选、选题聚类 | "有哪些待写选题" "选题分了哪些类别" | `topics.md` |
| 账号管理 | 查看发布账号和人设 | "有哪些可用账号" "公众号账号什么情况" | `accounts.md` |
| 知识库搜索 | 语义搜索知识库 | "搜索产品相关资料" "知识库里有什么" | `knowledge.md` |
| 系统状态 | 查看并发限制和系统配置 | "系统现在运行状态如何" | `system.md` |

根据用户意图参考对应说明文件了解接口参数、回包结构和工作流。

---

## 接口调用规范

### 统一入口

```
POST {CONTENTHUB_HOST}/api/v1/agent/gateway
```

- `CONTENTHUB_HOST` 为 Content Hub 部署地址，如 `http://your-server:5173`

### 鉴权

- Header：`Authorization: Bearer $CONTENTHUB_API_KEY`
- `CONTENTHUB_API_KEY` 从环境变量获取，格式 `chk-xxxxxxxx`
- 若未设置，提示用户：`export CONTENTHUB_API_KEY=<你的apikey>`
- API Key 需在 Content Hub 后台配置（.env 中 `AGENT_API_KEY` 或系统配置中设置）

### 请求格式

- **Method**：POST
- **Content-Type**：application/json
- **Body**：JSON，`api_name` 指定接口，其余为接口参数，**每次请求必须带 `skill_version`**

```bash
curl -X POST "{CONTENTHUB_HOST}/api/v1/agent/gateway" \
  -H "Authorization: Bearer $CONTENTHUB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"api_name": "/contents/search", "keyword": "测试", "page": 1, "page_size": 10, "skill_version": "1.0.0"}'
```

### 请求 few-shot

**正确：业务参数平铺在 body 顶层。**

```json
{"api_name":"/contents/search","keyword":"测试","page":1,"page_size":10,"skill_version":"1.0.0"}
```

**错误：不要把业务参数包在 `params` 内。**

```json
{"api_name":"/contents/search","params":{"keyword":"测试"},"skill_version":"1.0.0"}
```

### 响应格式

```json
{
  "errcode": 0,
  "data": { ... }
}
```

- `errcode` 为 0 表示成功，非 0 时表示错误
- 发送 `{"api_name": "/_list"}` 可查看所有可用接口及描述

### 通用规则

1. **版本上报**：每次请求 body 必须包含 `"skill_version": "1.0.0"`（取本文件顶部 version 字段的值）
2. **参数平铺**：业务参数必须和 `api_name`、`skill_version` 放在同一层；不要包在 `params`、`data`、`body` 等对象里
3. **能力文档预检**：调用任何接口前，必须先根据「支持的能力」表阅读对应说明文件，确认接口参数和回包字段含义；禁止仅凭字段名或经验猜测含义
4. **字段解释优先级**：解释接口回包时，以对应说明文件中的字段说明为准
5. **结果展示**：列表用编号展示方便选择；展示接口回包信息时，字段禁止直接翻译，应参考文件中的说明内容提供
6. **上下文衔接**：对话中记住已查询的内容 ID、选题 ID，后续操作无需用户重复提供
7. **分页规范**：分页接口使用 `page`（从 1 开始）和 `page_size` 参数；回包中 `total` 为总数
