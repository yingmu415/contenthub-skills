# analytics — 数据分析

查看数据大盘概览和内容表现排行。

## 接口

### `/analytics/overview` — 数据大盘概览

**请求参数：** 无

**回包：**

| 字段 | 说明 |
|------|------|
| `stats` | 汇总统计对象 |
| `stats.total_published` | 总发布数 |
| `stats.total_with_metrics` | 有数据回传的发布数 |
| `stats.total_views` | 总阅读量 |
| `stats.total_likes` | 总点赞数 |
| `stats.total_comments` | 总评论数 |
| `stats.total_shares` | 总转发数 |
| `stats.total_collects` | 总收藏数 |
| `stats.avg_engagement_score` | 平均互动率 |
| `daily_trends[]` | 每日趋势数组 |
| `daily_trends[].date` | 日期 |
| `daily_trends[].count` | 当日发布数 |
| `daily_trends[].views` | 当日阅读量 |
| `daily_trends[].engagement_score` | 当日互动率 |
| `platform_distribution[]` | 平台分布数组 |
| `platform_distribution[].platform` | 平台名称 |
| `platform_distribution[].count` | 该平台发布数 |
| `platform_distribution[].views` | 该平台总阅读量 |

### `/analytics/content-performance` — 内容表现排行

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `platform` | string | 否 | 按平台筛选（wechat / xiaohongshu / douyin） |
| `sort_by` | string | 否 | 排序字段：`engagement_score`（默认）、`views`、`likes` |
| `page` | int | 否 | 页码，默认 1 |
| `page_size` | int | 否 | 每页条数，默认 20，最大 100 |

**回包：**

| 字段 | 说明 |
|------|------|
| `items[]` | 内容表现列表 |
| `items[].content_id` | 内容 ID |
| `items[].title` | 内容标题 |
| `items[].platform` | 发布平台 |
| `items[].account_name` | 发布账号 |
| `items[].views` | 阅读量 |
| `items[].likes` | 点赞数 |
| `items[].comments` | 评论数 |
| `items[].shares` | 转发数 |
| `items[].engagement_score` | 互动率 |
| `items[].publish_time` | 发布时间 |
| `total` | 总条数 |

## 工作流

1. 用户问"数据怎么样"或"大盘"时，调 `/analytics/overview`
2. 展示汇总数据（总发布、总阅读、互动率）+ 近期趋势 + 平台分布
3. 用户问"哪篇表现最好"时，调 `/analytics/content-performance` 按互动率降序
4. 可指定平台和排序字段进一步筛选
5. 翻页通过 `page` 参数递增

## 输出格式

- 概览数据用卡片式展示：总数、趋势、分布
- 表现排行用编号列表，展示标题、阅读量、互动率、发布时间
- 互动率为百分比格式（如 3.5%）
