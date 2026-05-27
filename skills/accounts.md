# accounts — 账号管理

查看已配置的发布账号及其人设信息。

## 接口

### `/accounts/list` — 账号列表

**请求参数：** 无（agent 用户默认查看所有账号）

**回包：**

| 字段 | 说明 |
|------|------|
| `items[]` | 账号列表 |
| `items[].id` | 账号 ID |
| `items[].account_name` | 账号名称 |
| `items[].platform` | 平台：wechat / xiaohongshu / douyin |
| `items[].account_type` | 账号类型（订阅号、服务号、个人号等） |
| `items[].persona` | 人设描述（AI 生成内容时的风格指导） |
| `items[].publish_frequency` | 发布频率配置 |
| `items[].status` | 账号状态（active / inactive） |
| `items[].auth_status` | 认证状态 |
| `total` | 总条数 |

## 工作流

1. 用户问"有哪些账号"时，调 `/accounts/list`
2. 按平台分组展示，每组列出账号名称、人设、状态
3. **作为筛选前提**：当其他接口需要按账号筛选但用户给的是账号名称时，先调此接口匹配名称得到 `account_id`，再传入目标接口：
   - 查某账号的选题池选题 → 得到 `id` 后调 `/topics/pool-items` 传 `account_ids:[id]`
   - 查某账号的内容列表 → 得到 `id` 后调 `/contents/search` 传 `account_id`
4. 人设信息较长时展示前 100 字，用户追问时再展开

## 输出格式

- 按平台分组展示，标注每个平台下的账号数量
- 主要内容：账号名称、人设简述、状态
- 人设信息较长时可展示前 100 字
