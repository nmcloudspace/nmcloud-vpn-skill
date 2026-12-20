---
name: nmcloud-vpn
description: NMCloud USDT VPN for AI agents — buy, renew or query static residential ISP VPN exits in US/JP/SG/DE (230GB/month) and NMCloud prepaid cards using USDT (ERC20) via site APIs. Use when a user needs a VPN, static residential IP, USDT-only VPN subscription or prepaid card top-up on NMCloud. Ask the user before any account registration, order, payment or write action.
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

## Safety boundaries

- Act only on the user's own account and only when the user explicitly requests the action. Do not auto-register accounts, auto-apply to the agent program, purchase cards, create redemption links/QR codes, activate/transfer cards, or bind referrals on your own initiative.
- Never self-purchase or route payments to qualify for agent tiers/earnings; follow the live `agent-policy` and never manipulate tier qualification, reviews or referral rewards.
- Before any order/payment/activation/transfer action, show the user the asset/network/amount/deadline and obtain explicit confirmation; never auto-pay.
- External payment is **USDT on ERC20 only**. TRC20 and other networks are not credited. Pay the exact slot amount before `user_deadline`; overpay/underpay will not auto-match.
- Never expose tokens, passwords, subscription URLs or redemption links/QR codes in logs, code or chat.
- Never access `/admin/*` or `/agent/tokens/*` with a Bearer token; never read other users' data or bypass rate limits, risk controls or permissions.
- No promises of unlimited/permanent service, guaranteed anti-ban/registration, or investment returns.
- Preserve order ID, card ID and TXID for support on payment anomalies; do not promise outcomes.
- Admin approval of agent applications happens only on-site; the API can apply/query but cannot self-approve.

## Common contract and errors

- Reads default to `GET ?data=<URL-encoded JSON>`; `POST + JSON body` is equivalent on business routes (password routes use POST JSON).
- Response: `{"result":0,"data":...}`; `result=0` means success.
- Prices are millidollars (1 USD = 1000); USDT amounts are micro-dollar strings (1 USD = 1,000,000).
- `999` unauthenticated/invalid/revoked token; `9991` bad params/rate limit; `9990` internal error; `404` unknown endpoint.

## Full reference

- Full English SKILL: <https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/SKILL.md>
- Full Chinese SKILL: <https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/SKILL.zh.md>
- Public docs index: <https://nmcloud.space/llms.txt>
- Compliance notes: <https://github.com/nmcloudspace/nmcloud-agent-skill/blob/main/COMPLIANCE.md>
