# Content Hub Skills

为 AI Agent 提供 Content Hub 内容营销平台能力的 Skill 集合，支持内容搜索、数据分析、选题浏览、账号管理、知识库检索等功能。

## 安装

```bash
npx skills add yingmu415/contenthub-skills -g
```

## 配置

访问 [https://agent.anyuegroup.com.cn:8000/skills](https://agent.anyuegroup.com.cn:8000/skills) 登录获取 API Key，然后设置环境变量：

```bash
export CONTENTHUB_API_KEY=<你的 API Key>
export CONTENTHUB_HOST=https://agent.anyuegroup.com.cn:8000
```

> API Key 在 Content Hub 的 `.env` 文件中通过 `AGENT_API_KEY` 配置，也可在系统配置页面中动态设置。

## 使用

安装后直接用自然语言与 AI Agent 对话即可：

```
"最近生成了哪些内容"
"这个月数据怎么样"
"有哪些待写的选题"
"看看我的账号列表"
"搜索知识库里的产品资料"
"系统现在什么状态"
```

## 功能

| 能力 | 说明 | 详细文档 |
|------|------|----------|
| 内容搜索 | 搜索/列出内容，查看内容详情 | [`contents.md`](skills/contents.md) |
| 数据分析 | 大盘概览、内容表现排行 | [`analytics.md`](skills/analytics.md) |
| 选题浏览 | 选题候选列表、选题聚类 | [`topics.md`](skills/topics.md) |
| 账号管理 | 查看发布账号和人设 | [`accounts.md`](skills/accounts.md) |
| 知识库搜索 | 语义搜索知识库 | [`knowledge.md`](skills/knowledge.md) |
| 系统状态 | 查看并发限制和系统配置 | [`system.md`](skills/system.md) |

## 版本

当前版本：**1.0.0**

每次请求自动携带版本号，服务端可通过 `upgrade_info` 字段通知升级。

## 许可证

[Apache-2.0](./LICENSE)
