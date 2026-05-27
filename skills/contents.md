# contents — 内容搜索与详情

搜索/列出内容，查看单条内容详情。

## 接口

### `/contents/search` — 搜索/列出内容

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `keyword` | string | 否 | 搜索关键词，匹配标题和正文 |
| `status` | string | 否 | 内容状态筛选：`draft`、`ready`、`published`、`archived`、`generating` |
| `account_id` | int | 否 | 按发布账号筛选 |
| `page` | int | 否 | 页码，从 1 开始，默认 1 |
| `page_size` | int | 否 | 每页条数，默认 20，最大 200 |

**回包：**

| 字段 | 说明 |
|------|------|
| `items[]` | 内容列表 |
| `items[].id` | 内容 ID |
| `items[].title` | 内容标题 |
| `items[].status` | 状态：draft / ready / published / archived / generating |
| `items[].account_name` | 关联账号名称 |
| `items[].platform` | 发布平台（wechat / xiaohongshu / douyin） |
| `items[].candidate_title` | 关联选题标题 |
| `items[].created_at` | 创建时间 |
| `items[].updated_at` | 更新时间 |
| `total` | 总条数 |
| `page` | 当前页码 |
| `page_size` | 每页条数 |

### `/contents/get` — 内容详情

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `content_id` | int | 是 | 内容 ID |

**回包：**

| 字段 | 说明 |
|------|------|
| `id` | 内容 ID |
| `title` | 内容标题 |
| `body` | 正文内容（HTML 格式） |
| `summary` | 摘要 |
| `tags` | 标签数组 |
| `status` | 内容状态 |
| `account_id` | 关联账号 ID |
| `account_name` | 关联账号名称 |
| `platform` | 发布平台 |
| `topic_candidate_id` | 关联选题 ID |
| `candidate_title` | 关联选题标题 |
| `candidate_angle` | 选题角度 |
| `recommended_format` | 推荐格式 |
| `recommended_crowd` | 推荐人群 |
| `quality_score` | 选题质量评分 |
| `keywords` | 关键词 |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |

## 工作流

1. 用户问"有哪些内容"或搜索关键词时，调 `/contents/search`
2. 从 `items` 取内容列表，展示标题、状态、账号、选题、更新时间
3. 用户选择某条内容后，用 `content_id` 调 `/contents/get` 获取详情
4. 详情展示：标题、状态、正文摘要、关联选题信息、关键词
5. 翻页：通过 `page` 参数递增

## 输出格式

- 搜索/列表结果用编号展示，方便用户通过数字选择
- 重点展示：标题、状态、账号名称、选题标题、更新时间
- 详情展示：按区块展示标题、正文、关联选题、关键词
- 正文较长时先展示前 200 字摘要
