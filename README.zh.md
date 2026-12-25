# NMCloud VPN Agent SKILL

NMCloud 面向 VPN 需求的官方 Agent Skill：美国/日本/新加坡/德国静态住宅 ISP VPN 出口，每月 230GB，另有独立 $1 三天体验包（10GB 总量），对外仅支持 USDT（ERC20）支付，并支持储值卡。

> 官网：<https://nmcloud.space/>  
> API Base：<https://api.nmcloud.space>  
> 完整 NMCloud Agent SKILL：<https://github.com/nmcloudspace/nmcloud-agent-skill>

## 安装

```bash
npx skills add nmcloudspace/nmcloud-vpn-skill
```

或将 [`SKILL.zh.md`](./SKILL.zh.md) / [`SKILL.md`](./SKILL.md) 放入 Agent 的 skills 目录。

SKILL 要求 Agent 先通过 Content API 读取最新文档，并且只在用户明确确认后操作用户自己的账号（下单、支付、激活等）。不包含硬编码凭证，Token 必须来自密钥管理器。SKILL 同时覆盖常规 230GB/月 套餐与独立 `$1 三天体验包`（3 天 / 10GB 总量 / US、JP、SG、DE / 仅 USDT ERC20，仅支持 POST 下单入口）。

## 文件说明

| 文件 | 用途 |
|---|---|
| [`SKILL.md`](./SKILL.md) | 英文 VPN Agent SKILL |
| [`SKILL.zh.md`](./SKILL.zh.md) | 中文 VPN Agent SKILL |
| [`llms.txt`](./llms.txt) | 公开文档索引 |
| [`examples/quickstart.md`](./examples/quickstart.md) | API 快速开始示例 |
| [`COMPLIANCE.md`](./COMPLIANCE.md) | 安全与合规边界 |
| [`LICENSE`](./LICENSE) | MIT 许可（品牌素材除外） |
| [`assets/`](./assets/) | NMCloud v4 品牌素材 |

## 链接

- 官网：<https://nmcloud.space/>
- 代理/产品概览：<https://nmcloud.space/agent-overview/>
- Agent SKILL 页面：<https://nmcloud.space/zh/agent-skill/>
- 代理政策：<https://nmcloud.space/help#agent-policy>
- LLM 公开文档索引：<https://nmcloud.space/llms.txt>
- 主 Skill 仓库：<https://github.com/nmcloudspace/nmcloud-agent-skill>
- 只读 MCP Server：<https://github.com/nmcloudspace/nmcloud-mcp>
