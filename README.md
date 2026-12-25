# NMCloud VPN Agent SKILL

VPN-focused official Agent Skill for NMCloud — static residential ISP VPN exits in the US, Japan, Singapore and Germany (230 GB/month), the standalone $1 3-Day Trial package (10GB total), USDT (ERC20) payment and prepaid cards.

> Canonical site: <https://nmcloud.space/>  
> API base: <https://api.nmcloud.space>  
> Full NMCloud Agent SKILL: <https://github.com/nmcloudspace/nmcloud-agent-skill>

## Install

```bash
npx skills add nmcloudspace/nmcloud-vpn-skill
```

Or copy [`SKILL.md`](./SKILL.md) (English) / [`SKILL.zh.md`](./SKILL.zh.md) (Chinese) into your agent's skills directory.

The Skill tells the agent to read live documentation through the Content API first, then operate only on the user's account with explicit user confirmation for orders, payments and account changes. It does not include hardcoded credentials; tokens must come from a secret manager. The Skill covers both standard 230 GB/month plans and the standalone `$1 3-Day Trial` package (3 days / 10GB total / US, JP, SG, DE / USDT ERC20 only, POST-only order entry).

## Contents

| File | Purpose |
|---|---|
| [`SKILL.md`](./SKILL.md) | VPN-focused Agent SKILL (English) |
| [`SKILL.zh.md`](./SKILL.zh.md) | VPN-focused Agent SKILL (Chinese) |
| [`llms.txt`](./llms.txt) | Public documentation index |
| [`examples/quickstart.md`](./examples/quickstart.md) | API quickstart examples |
| [`COMPLIANCE.md`](./COMPLIANCE.md) | Safety and compliance boundaries |
| [`LICENSE`](./LICENSE) | MIT license (brand assets excluded) |
| [`assets/`](./assets/) | NMCloud v4 brand assets |

## Links

- Website: <https://nmcloud.space/>
- Agent overview: <https://nmcloud.space/agent-overview/>
- Agent SKILL page: <https://nmcloud.space/agent-skill/>
- Agent policy: <https://nmcloud.space/help#agent-policy>
- Full public docs: <https://nmcloud.space/llms.txt>
- Main Skill repository: <https://github.com/nmcloudspace/nmcloud-agent-skill>
- Read-only MCP server: <https://github.com/nmcloudspace/nmcloud-mcp>
