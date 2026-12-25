---
name: nmcloud-vpn
description: NMCloud USDT VPN for AI agents — buy, renew or query static residential ISP VPN exits in US/JP/SG/DE (230GB/month), the $1 3-day trial package (10GB total), and NMCloud prepaid cards using USDT (ERC20) via site APIs. Use when a user needs a VPN, static residential IP, USDT-only VPN subscription, trial package or prepaid card top-up on NMCloud. Ask the user before any account registration, order, payment or write action.
---

# NMCloud VPN Agent SKILL

Focused VPN entry point for NMCloud. It shares the same backend, accounts, permissions and business rules as the full `nmcloud` SKILL; read current docs through the Content API before acting. Only operate on the user's own account and only when the user explicitly requests the action.

## Setup

```bash
# 1) API base: production https://api.nmcloud.space
export ANONY_BASE="https://api.nmcloud.space"

# 2) Agent Token: load from your secret manager; never hardcode, print or commit it
export ANONY_TOKEN="asan_..."   # replace with a token from your secret store

# Only if the user explicitly asks to create or reuse an Agent account/token:
# follow the current `api-user` guide from the Content API.
# Ask the user first; use a strong password chosen by the user; never
# auto-register accounts or reuse example credentials. Capture the returned
# token directly into the secret manager and do not echo it into logs/history.
```

**Security**: Treat an Agent Token as an account password. Ask the user before creating or using an account/token; store tokens only in a secret manager or protected environment; never put real tokens or passwords in prompts, shell history, logs, code or commits. If a token leaks, sign in with the password to revoke it and issue a new one. Limits: 10 active tokens per user; 20 successful registrations per IP per day.

## Content API (read first, then act)

```bash
# Public catalog and user API guide (anonymous)
curl -sS "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22en%22%7D"
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22api-user%22%2C%22lang%22%3A%22en%22%7D"

# Authenticated documents (after user sign-in / token is available)
curl -sS "$ANONY_BASE/content/catalog?data=%7B%22lang%22%3A%22en%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

- Handbooks/policies live in the Content API; re-read `api-user`, `agent-policy`, `help-faq` and `user-guide` before acting.
- Public docs are anonymous; `agent-guide` and `api-agent` require sign-in.
- Cite the returned `canonical_url`; never fabricate or bypass authenticated content.

## VPN workflow

1. **Read the live docs**: public `user-guide`, `help-faq`, `agent-policy` and `api-user` via `/ano/content/doc`; after sign-in read `agent-guide` and `api-agent` via `/content/doc`.
2. **Check account and offers**: `GET /home/data?data={}` for role/balance/config; `GET /ano/pricing?data={}` for public pricing; `GET /skus/list?data={}` with Bearer for current SKUs.
3. **Order and pay only after explicit user confirmation**: follow `api-user` for exact request fields. The normal flow is `POST /orders/create` (use the current SKU ID and payment source from the doc), `GET /payments/usdt?data={"orderid":...}` for the USDT payment slot, then poll `GET /orders/get?data={"orderid":...}` until paid/delivered. Show the user the asset, network, exact amount and deadline first.
4. **Get the subscription**: `GET /vpn/list?data={}` returns the subscription link. Treat subscription URLs as secrets.
5. **Prepaid cards / agent program**: only on explicit user request, and only after reading `api-agent` / `agent-guide`. Do not auto-apply to the agent program, purchase cards, generate redemption links or activate/transfer cards for self-serving qualification, tier inflation or earnings manipulation.

## $1 3-Day Trial package (dedicated POST entry)

- Trial is a standalone SKU (3 days / 10GB total / US, JP, SG, DE / USDT ERC20 only, $1); it never merges with or extends a paid subscription and does not auto-renew.
- Check availability with `GET /trial/status?data={}` (or `POST /trial/status` JSON) and create the order with `POST /trial/order` JSON body `{"device_id":"..."}`. **GET `/trial/order` is rejected**; the generic `/orders/create` endpoint rejects the trial SKU.
- Web and Agent API (Bearer or cookie) share the same endpoint and the same limits: one successful trial per account (lifetime), one active/pending trial per account/device, per-IP 24h/lifetime counts, optional per-IP whitelist (IP-only; account lifetime is never exempt), daily (UTC+8) and campaign total limits, concurrent trial seats, global trial daily traffic (30GB default), and paid-user priority protection. The trial SKU is never shown in public pricing or the normal SKU list.
- Admin-created trial SKUs must keep the invariant: price 1000 millidollars ($1), `DELIVER_TYPE_VPN`, USDT only, `traffic_gb=10`, `duration_days=3`, and all registered roles (REGULAR/AGENT/ADMIN); trial SKU price/type/payment/roles/config are immutable.
- Payment window is **1 hour** (same as normal USDT slots); after timeout the order is closed and the UI asks the user to place a new order (same-order restart is not supported). Trial holds a seat while reserved; expiry releases the reservation without consuming the account lifetime quota.
- Late-payment grace: a timed-out/rejected trial slot keeps its original order association for a 24-hour grace window and is not reused immediately. A late USDT transfer within that window is matched to the original trial order and enters `PAYMENT_REVIEW` (not `UNMATCHED`); admins can inspect it and either `recover_paid` (consumes current quota/limits) or reject/refund manually.
- Always confirm the trial purchase and USDT transfer with the user first; show the $1 amount, network (ERC20) and deadline. Never automate or batch-buy trials, and never use a trial to bypass risk controls or per-account rules. If a transfer is late, keep the tx hash/order id and contact support; do not send another payment to an expired order.

## Safety boundaries

- Act only on the user's own account and only when the user explicitly requests the action. Do not auto-register accounts, auto-apply to the agent program, purchase cards, create redemption links/QR codes, activate/transfer cards, or bind referrals on your own initiative.
- Never self-purchase or route payments to qualify for agent tiers/earnings; follow the live `agent-policy` and never manipulate tier qualification, reviews or referral rewards.
- Before any order/payment/activation/transfer action, show the user the asset/network/amount/deadline and obtain explicit confirmation; never auto-pay.
- External payment is **USDT on ERC20 only**. TRC20 and other networks are not credited. Pay the exact slot amount (0.001-step, display/copy 3 decimals) before the unified 1-hour `user_deadline`; overpay/underpay will not auto-match.
- Never expose tokens, passwords, subscription URLs or redemption links/QR codes in logs, code or chat.
- Never access `/admin/*` or `/agent/tokens/*` with a Bearer token; never read other users' data or bypass rate limits, risk controls or permissions.
- No promises of unlimited/permanent service, guaranteed anti-ban/registration, or investment returns.
- Preserve order ID, card ID and TXID for support on payment anomalies; do not promise outcomes.
- Admin approval of agent applications happens only on-site; the API can apply/query but cannot self-approve.

## Common contract and errors

- Reads default to `GET ?data=<URL-encoded JSON>`; `POST + JSON body` is equivalent on business routes (password routes use POST JSON). Trial order creation is **POST-only** (`POST /trial/order` JSON).
- Response: `{"result":0,"data":...}`; `result=0` means success.
- Prices are millidollars (1 USD = 1000); USDT amounts are micro-dollar strings (1 USD = 1,000,000); USDT slot payments use 0.001-step amounts (display/copy 3 decimals, e.g. $1.000–$1.099) and a unified 1-hour deadline.
- `999` unauthenticated/invalid/revoked token; `9991` bad params/rate limit; `9990` internal error; `404` unknown endpoint.

## Full reference

- Full English SKILL: <https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/SKILL.md>
- Full Chinese SKILL: <https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/SKILL.zh.md>
- Agent SKILL page: <https://nmcloud.space/agent-skill/>
- Public docs index: <https://nmcloud.space/llms.txt>
- Compliance notes: <https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/COMPLIANCE.md>
