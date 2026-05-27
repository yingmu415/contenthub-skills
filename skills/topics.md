# topics — 选题浏览

查看选题候选、选题聚类（话题分类）、选题池中的选题。

## 接口

### `/topics/list` — 选题候选列表

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `source_config_id` | int | 否 | 按数据源筛选 |
| `topic_pool_id` | int | 否 | 按选题池筛选 |
| `topic_cluster_ids` | int[] | 否 | 按选题聚类 ID 列表筛选 |

**回包：**

| 字段 | 说明 |
|------|------|
| `items[]` | 选题候选列表 |
| `items[].id` | 选题 ID |
| `items[].candidate_title` | 选题标题 |
| `items[].candidate_angle` | 选题角度（写作切入方向） |
| `items[].recommended_format` | 推荐格式（如"硬广"、"软文"、"测评"） |
| `items[].recommended_crowd` | 推荐目标人群 |
| `items[].quality_score` | 质量评分（0-100） |
| `items[].topic_cluster_id` | 所属聚类 ID |
| `items[].source_names` | 数据来源名称列表 |
| `items[].content_goal` | 内容目标（引流/转化/品牌等） |
| `items[].status` | 选题状态 |
| `items[].created_at` | 创建时间 |
| `total` | 总条数 |

### `/topics/clusters` — 选题聚类列表

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `source_config_id` | int | 否 | 按数据源筛选 |

**回包：**

| 字段 | 说明 |
|------|------|
| `items[]` | 聚类列表 |
| `items[].id` | 聚类 ID |
| `items[].topic_name` | 话题名称 |
| `items[].topic_code` | 话题编码 |
| `items[].topic_level` | 层级（1=一级话题, 2=二级...） |
| `items[].parent_topic_id` | 父话题 ID |
| `items[].summary` | 话题摘要 |
| `items[].keywords_json` | 关键词列表 |
| `items[].keyword_count` | 关键词数量 |
| `items[].source_names` | 关联数据源名称列表 |
| `total` | 总条数 |

### `/topics/pool-items` — 选题池选题列表（按维度筛选）

获取已入池的选题，按(选题, 池)分组返回，每组按账号展开。支持多维度组合筛选和分页。

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `account_ids` | int[] | 否 | **按账号筛选**，传入账号 ID 列表，只返回分配给这些账号的入池选题 |
| `account_id` | int | 否 | 单个账号 ID 的快捷写法（与 account_ids 等效，二选一） |
| `pool_type` | string | 否 | **按池类型筛选**，如 `"wechat"`、`"xiaohongshu"` |
| `topic_cluster_id` | int | 否 | **按所属主题筛选**，传入聚类 ID，只返回属于该话题的选题 |
| `topic_pool_id` | int | 否 | **按具体选题池筛选**，传入池 ID |
| `source_config_id` | int | 否 | 按数据源筛选 |
| `status` | string | 否 | 按入池状态筛选，如 `"pending"`、`"generated"`、`"published"` |
| `keyword` | string | 否 | 按选题标题关键词搜索 |
| `page` | int | 否 | 页码，从 1 开始，默认 1 |
| `page_size` | int | 否 | 每页条数，默认 20，最大 200 |

**回包：**

| 字段 | 说明 |
|------|------|
| `items[]` | 分组后的选题列表，每个元素是一个(选题, 池)分组 |
| `items[].topic_candidate_id` | 选题候选 ID |
| `items[].candidate_title` | 选题标题 |
| `items[].topic_pool_id` | 选题池 ID |
| `items[].pool_name` | 选题池名称 |
| `items[].topic_cluster_id` | 所属聚类 ID |
| `items[].cluster_name` | 所属聚类/主题名称 |
| `items[].generated_by` | 选题生成方式（`"template"`、`"matrix_generation"` 等） |
| `items[].accounts[]` | 该选题在各账号下的分配情况 |
| `items[].accounts[].pool_item_id` | 池项 ID（唯一标识一次入池分配） |
| `items[].accounts[].account_id` | 账号 ID |
| `items[].accounts[].account_name` | 账号名称 |
| `items[].accounts[].platform` | 平台（wechat_official / xiaohongshu 等） |
| `items[].accounts[].status` | 该账号下选题状态（pending / generated / published） |
| `items[].accounts[].final_priority` | 优先级排序值 |
| `items[].accounts[].content_count` | 该选题+账号下已生成的内容数 |
| `items[].total_content_count` | 该选题在所有账号下已生成的内容总数 |
| `items[].survival_context` | 生存语境（选题背景描述） |
| `total` | 总条数（分组数） |
| `page` | 当前页码 |
| `page_size` | 每页条数 |

## 工作流

### 名称→ID 两步解析（重要）

`/topics/pool-items` 筛选参数都是 ID，但用户通常用名称描述。遇到以下情况先解析：

| 用户说 | 需要传入 | 解析方法 |
|--------|---------|---------|
| 账号名（如"大象回家聊开了"） | `account_ids` | 先调 `/accounts/list`，匹配 `account_name` 得到 `id` |
| 主题/聚类名（如"高知高敏感"） | `topic_cluster_id` | 先调 `/topics/clusters`，匹配 `topic_name` 得到 `id` |
| 池名（如"手动导入选题池"） | `topic_pool_id` | 先调 `/topics/pool-items` 不带筛选，从回包的 `pool_name` 中找到对应的 `topic_pool_id` |
| 池类型（如"公众号"、"小红书"） | `pool_type` | 直接传字符串，无需解析（值如 `"wechat"`、`"xiaohongshu"`） |

### 常用工作流

1. 用户问"有哪些选题"时 → 调 `/topics/list`，展示候选列表
2. 用户问"选题分了哪些类别"时 → 调 `/topics/clusters`，按层级展示话题树
3. **用户问"某个账号有哪些选题"时** → 两步：
   - 先调 `/accounts/list` 找到账号 ID
   - 再调 `/topics/pool-items` 传入 `account_ids:[账号ID]`
4. **用户问"某个主题下有哪些选题"时** → 两步：
   - 先调 `/topics/clusters` 找到聚类 ID
   - 再调 `/topics/pool-items` 传入 `topic_cluster_id`
5. 用户问"公众号池里有啥" → 直接调 `/topics/pool-items` 传 `pool_type:"wechat"`
6. 多维度组合筛选 → 如"账号 X + 主题 Y"：分别解析 ID 后组合传入
7. 用户选择某个入池选题后，可用 `candidate_title` 搜索关联内容（`/contents/search?keyword=标题`）

## 输出格式

- 选题候选列表按质量评分降序展示
- 聚类按层级缩进展示话题树结构
- 入池选题按(选题, 池)分组展示，每组标题为"选题名 @ 池名"
- 每组下按账号展开，标注各账号的状态和已生成内容数
- 选题标题和角度是核心字段，优先展示
- 质量评分用星级或百分制展示
