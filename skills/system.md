# system — 系统状态

查看 Content Hub 运行时状态和系统配置。

## 接口

### `/system/status` — 系统状态

**请求参数：** 无

**回包：**

| 字段 | 说明 |
|------|------|
| `pipeline` | 流水线配置对象 |
| `pipeline.max_per_team` | 每团队最大并发流水线数 |
| `pipeline.max_total` | 全系统最大并发流水线数 |
| `pipeline.score_threshold` | 选题评分门槛 |
| `pipeline.match_threshold` | 账号匹配门槛 |
| `configs[]` | 系统配置列表 |
| `configs[].key` | 配置键名 |
| `configs[].value` | 配置值 |
| `configs[].group` | 配置分组（如 model / pipeline / generation） |

## 工作流

1. 用户问"系统状态"或"当前配置"时，调 `/system/status`
2. 展示流水线并发限制和关键配置
3. 用户问特定配置时（如"评分门槛是多少"），从 `configs` 中查找对应项

## 输出格式

- 流水线配置用卡片式展示关键限制
- 系统配置按分组展示，标注配置键和值
- 敏感配置（如 API key）不会返回
