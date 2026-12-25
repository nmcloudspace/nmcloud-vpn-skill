---
name: nmcloud-vpn
description: NMCloud USDT VPN（AI Agent 专用）——通过站点 API 购买、续费或查询美国/日本/新加坡/德国静态住宅 ISP VPN（230GB/月）、$1 三天体验包（10GB 总量）及 NMCloud 储值卡，对外仅支持 USDT（ERC20）。适用于用户需要 VPN、静态住宅 IP、仅 USDT 支付的 VPN 订阅、体验包或储值卡充值；任何注册、下单、支付或写操作前必须先征得用户同意。
---

# NMCloud VPN Agent SKILL

NMCloud 面向 VPN 需求的聚焦入口，与完整 `nmcloud` SKILL 共用后端、账号、权限和业务规则；操作前先通过 Content API 读取最新文档。只操作用户自己的账号，且仅在用户明确要求时执行。

## Setup

```bash
# 1) API Base：线上 https://api.nmcloud.space
export ANONY_BASE="https://api.nmcloud.space"

# 2) Token：从密钥管理器加载；不要硬编码、打印或提交
export ANONY_TOKEN="asan_..."   # 替换为密钥库中的 Token

# 仅在用户明确要求创建/复用 Agent 账号或 Token 时，按 Content API 返回的最新 api-user 文档操作：
# 先征得用户同意；使用用户设定的强密码；不得自动注册账号或复用示例密码；
# 将返回的 Token 直接写入密钥库，不要回显到日志/命令历史。
```

**安全**：Token 等同账号密码。创建或使用账号/Token 前先询问用户；只存放在密钥管理器或受保护环境；不要把真实 Token 或密码写入提示词、命令历史、日志、代码或提交。泄露后用密码登录吊销并重签。每用户活跃 Token 上限 10；每 IP 每日成功注册上限 20。

## Content API（先读文档，再操作）

```bash
# 公开目录与用户 API 文档（匿名）
curl -sS "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22zh%22%7D"
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22api-user%22%2C%22lang%22%3A%22zh%22%7D"

# 登录后的目录（需要 Token）
curl -sS "$ANONY_BASE/content/catalog?data=%7B%22lang%22%3A%22zh%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

- 手册与政策以 Content API 为准；操作前重读 `api-user`、`agent-policy`、`help-faq`、`user-guide`。
- 公开文档可匿名读；`agent-guide`、`api-agent` 需登录。
- 引用返回的 `canonical_url`，不要伪造或绕过登录内容。

## VPN 工作流

1. **读取最新文档**：公开 `user-guide`、`help-faq`、`agent-policy`、`api-user`；登录后读 `agent-guide`、`api-agent`。
2. **确认账号与商品**：`GET /home/data?data={}` 查看角色/余额/配置；`GET /ano/pricing?data={}` 看公开定价；`GET /skus/list?data={}`（Bearer）获取当前 SKU。
3. **仅在用户明确确认后下单与支付**：严格按 `api-user` 的字段和流程操作；常见流程为 `POST /orders/create` → `GET /payments/usdt?data={"orderid":...}` → 轮询 `GET /orders/get?data={"orderid":...}`。先向用户展示资产、网络、精确金额和截止时间。
4. **获取订阅**：`GET /vpn/list?data={}` 返回订阅链接；订阅链接等同敏感凭证，不要泄露。
5. **储值卡/代理流程**：仅在用户明确要求且已阅读 `api-agent` / `agent-guide` 后操作；不得自动申请代理、购卡、生成兑换链接/二维码、激活或转送卡片以自我刷级、刷收益或操纵考核。

## $1 三天体验包（专用 POST 入口）

- 体验包是独立 SKU（3 天 / 10GB 总量 / US、JP、SG、DE / 仅 USDT ERC20 / $1），不合并、不顺延正式订阅，不自动续费。
- 先用 `GET /trial/status?data={}`（或 `POST /trial/status` JSON）查询可购状态，再用 `POST /trial/order` JSON（body `{"device_id":"..."}`）创建体验订单。**GET `/trial/order` 会被拒绝**；通用 `/orders/create` 拒绝体验 SKU。
- 网页端与 Agent API（Bearer 或 Cookie）共用同一接口与同一套限额：每账号终生 1 次成功购买、同账号/设备不可重复进行中、每来源 IP 24h/累计次数、可选 IP 白名单（仅 IP 白名单；账号终生次数不可豁免）、每日（UTC+8）与活动累计上限、并发体验席位、全局体验日流量（默认 30GB）与付费优先保护。体验 SKU 不出现在公开定价或普通 SKU 列表。
- 管理端创建/更新体验 SKU 必须满足不变量：价格 1000 毫美元（$1）、`DELIVER_TYPE_VPN`、仅 USDT、`traffic_gb=10`、`duration_days=3`、全部注册角色（REGULAR/AGENT/ADMIN）；体验 SKU 的价格/类型/支付方式/角色/发货参数不可修改。
- 支付时限为 **1 小时**（与正式 USDT 槽位统一）；超时后原订单关闭，前端引导重新下单（不支持同单重新发起支付）。体验预占期间占用席位；超时释放预占且不消耗账号终生次数。
- 迟到付款宽限：超时/拒绝的体验槽位保留原订单关联 24 小时，期间不立即复用；宽限窗内迟到的 USDT 转账会匹配到原体验订单并进入 `PAYMENT_REVIEW`（不会落入 `UNMATCHED`），管理员可查看并执行 `recover_paid`（按当前配额/限额消费后恢复）或拒绝/人工退款。
- 购买和 USDT 转账前必须先向用户展示金额、网络（ERC20）与截止时间并取得明确确认；不得自动或批量购买体验包，不得用体验包绕过风控和账号规则。若已逾期转账，请保留交易哈希/订单号并联系客服，不要向已过期订单二次转账。

## 内容与操作边界

- 只操作当前用户自己的账号，且仅在用户明确要求时执行；不得自动注册账号、自动申请代理、购买储值卡、生成兑换链接/二维码、激活/转送卡片或绑定推荐关系。
- 不得通过自购或安排支付来抬高代理等级/收益；遵守最新 `agent-policy`，不得操纵等级考核、审核或推荐奖励。
- 执行下单、支付、激活、转送前，向用户展示资产/网络/金额/截止时间并取得明确确认；不得自动付款。
- 对外支付仅 USDT（ERC20）；TRC20 及其他网络不会入账；必须按支付槽精确金额（0.001 步长，展示/复制 3 位小数）在统一 1 小时 `user_deadline` 前转账。
- 不泄露 Token、密码、订阅链接、兑换链接/二维码。
- 不访问 `/admin/*` 和 `/agent/tokens/*`（Bearer 无法访问）；不读取他人数据或绕过限流、风控、权限。
- 不承诺无限/永久服务、保证防封/注册成功或收益回报。
- 资金异常时保留订单号、卡号、交易哈希并引导联系站内客服，不自行承诺处理结果。
- 代理申请审批只由管理员在站内完成；API 只能申请和查询，不能审批自己。

## 通用契约与错误

- 读接口默认 `GET ?data=<URL-encoded JSON>`；业务路由同样支持 `POST + JSON body`（密码路由使用 POST JSON）；体验下单仅支持 **POST**（`POST /trial/order` JSON）。
- 响应统一 `{"result":0,"data":...}`；`result=0` 表示成功。
- 价格单位为毫美元（1 USD = 1000）；USDT 金额为微美元字符串（1 USD = 1,000,000）；USDT 槽位金额为 0.001 步长（展示/复制 3 位小数，如 $1.000–$1.099），统一支付时限 1 小时。
- `999` 未认证/Token 无效或吊销；`9991` 参数错误/限频；`9990` 内部错误；`404` 接口不存在。

## 完整参考

- 完整英文 SKILL：<https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/SKILL.md>
- 完整中文 SKILL：<https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/SKILL.zh.md>
- Agent SKILL 页面：<https://nmcloud.space/zh/agent-skill/>
- LLM 公开文档索引：<https://nmcloud.space/llms.txt>
- 合规说明：<https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/COMPLIANCE.md>
