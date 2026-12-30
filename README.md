# Domain availability for AI agents

Start with a public brand name. Get 12 ideas for free, check one `.com` for free, or compare all 12 at Cloudflare Registrar for **0.05 USDC total on Base**. The paid report ranks standard options by estimated three-year cost. Registration is a separate decision.

[Try a free preview](https://mcp-domain-intel.qdtns53.workers.dev/company?via=skill-readme) · [Read the skill](skills/domain-availability/SKILL.md) · [Inspect the listing on x402scan](https://www.x402scan.com/server/b038084a-e523-413f-87c6-ed5d8e7c8fdd)

## Which check do you need?

| Goal | MCP tool | Cost and result |
| --- | --- | --- |
| Explore a brand | `suggest_company_domains` · `{"company":"North Pine"}` | Free. Review the spelling and 12 **unchecked** ideas. |
| Verify one public ASCII .com | `check_com_availability` · `{"domain":"example.com"}` | Free, subject to a shared quota. One live registrar check with standard prices when available. |
| Compare the whole list | `check_company_domains` · `{"company":"North Pine"}` | 0.05 USDC for one completed report, even if all 12 are unavailable. Requires approval and an x402 wallet. |

Connect your MCP client to `https://mcp-domain-intel.qdtns53.workers.dev/mcp` using Streamable HTTP or [check one .com in the browser](https://mcp-domain-intel.qdtns53.workers.dev/com?via=skill-readme).

If a free lookup fails or hits the shared limit, the name's status remains unknown. Show `retryAfterSeconds` when present and let the user decide whether to retry. The estimate does not reserve a place. Never retry automatically or switch to a paid check on a quota error.

## Try this task

> Preview North Pine for free. Show the spelling and all 12 ideas. Inspect the unsigned quote and stop for approval. If I approve one 0.05 USDC report, show the lowest three-year cost in each currency and the cheapest exact brand match. Include the check time and renewal prices. Leave registration to me.

## Choose a name before registering

1. **Check the spelling.** North Pine becomes `northpine`. The preview uses ten extensions plus `getnorthpine.com` and `trynorthpine.com`. If one .com is all you need, use the free check.
2. **Compare matching terms.** Three years ≈ first year + two renewals at today's rate. A `$2` first year with `$24` renewals totals `$50`. A flat `$14` a year totals `$42`. These are illustrative prices. [Compare two quotes and annual extras locally for free](https://mcp-domain-intel.qdtns53.workers.dev/renewal-cost/?via=skill-readme).
3. **Weigh spelling against cost.** In a paid report, use `shortlist[].threeYearEstimate` within each currency. Compare the lowest estimate with the first `exactLabel: true` option in that currency, if available. An exact match keeps the normalized brand before the dot. If .com is essential, compare only the available .com entries.
4. **Recheck at the registrar.** The optional `humanReview.url` pre-fills the free brand form. It carries no paid results and places no order. Confirm availability, renewal price, taxes and add-ons with the seller before registering yourself. Some links are labeled ads and may earn us a commission.

## Use in Claude without a terminal

[Download the domain-availability ZIP](https://github.com/K56-y/domain-availability-skill/releases/download/skills-v1.0.0/domain-availability.zip) · [Review files and checksums](https://github.com/K56-y/domain-availability-skill/releases/tag/skills-v1.0.0) · [Free examples](https://x402-hub.qdtns53.workers.dev/en/research-tools/?via=github#domain-availability)

Use [Upload a skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) if enabled in your workspace. Select one skill ZIP, still compressed. Skip the automatic source archives. Hosted lookups need network access. The ZIP is pinned to `skills-v1.0.0`. For a three-year comparison with an older skill, explicitly ask for the first year plus two renewals.

## Install in Claude Code

Add the [K56-y community marketplace](https://github.com/K56-y/agent-research-tools) once, then install only the plugin you want.

```text
/plugin marketplace add K56-y/agent-research-tools
/plugin install startup-domains@k56-research
```

Start a new session and try `/startup-domains:domain-availability Suggest names for North Pine, free preview only`. No wallet or API key is bundled. No hooks or background jobs run on installation. Use public names only. Hosted URLs can be logged.

## Add the skill

Review the [instructions](skills/domain-availability/SKILL.md) first. The skill consists of Markdown instructions. It does not install a wallet or handle keys.

```sh
npx skills add K56-y/domain-availability-skill --skill domain-availability
```

For a paid check, use an existing x402 v2 client such as [Coinbase Wallet MCP](https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/wallet-mcp). See the [Domain Intel agent guide](https://mcp-domain-intel.qdtns53.workers.dev/agents?via=skill-readme).

## Inspect the service without paying

```sh
curl -q -fsS 'https://mcp-domain-intel.qdtns53.workers.dev/api/company/ideas?company=North%20Pine&via=github'
curl -q -i 'https://mcp-domain-intel.qdtns53.workers.dev/api/company/availability?company=North%20Pine&via=github'
```

The first response lists ten extensions and two .com variants. The second returns HTTP 402 and a payment challenge. Plain curl sends no payment. Use public names only because URLs may be logged.

## What a paid check covers

- One completed report costs 0.05 USDC even if no names are available. The operator of this repository provides the paid service.
- Check `checkedAt` and `items[].status`. Only standard available names enter `shortlist`. Each row includes `currency`, `firstYear`, `renewal` and `threeYearEstimate`. Future prices can change. Premium, restricted and unsupported names are separate from standard availability.
- Missing DNS records do not establish availability. Results reflect [Cloudflare Registrar](https://developers.cloudflare.com/api/registrar/registrations/methods/check/) eligibility at check time. Recheck before buying. No reservation, trademark review or registration is included.
- If a payment response is interrupted, check the receipt before any retry. Never provide a private key or recovery phrase.
