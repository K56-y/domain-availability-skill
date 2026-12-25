# Domain availability for AI agents

Give your agent a public brand name. Preview 12 domain candidates for free, then check the full list for **0.05 USDC on Base** with an existing x402 wallet. The report includes standard registration and renewal prices from Cloudflare Registrar at the time of the check.

[Try a free preview](https://mcp-domain-intel.qdtns53.workers.dev/company?via=skill-readme) · [Read the skill](skills/domain-availability/SKILL.md) · [Inspect the listing on x402scan](https://www.x402scan.com/server/b038084a-e523-413f-87c6-ed5d8e7c8fdd)

## Use in Claude without a terminal

[Download the domain-availability ZIP](https://github.com/K56-y/domain-availability-skill/releases/download/skills-v1.0.0/domain-availability.zip) · [Review files and checksums](https://github.com/K56-y/domain-availability-skill/releases/tag/skills-v1.0.0) · [Free examples](https://x402-hub.qdtns53.workers.dev/en/research-tools/?via=github#domain-availability)

Use [Upload a skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) if enabled in your workspace. Select one skill ZIP, still compressed. Skip the automatic source archives. Hosted lookups need network access.

## Install in Claude Code

Add the [K56-y community marketplace](https://github.com/K56-y/agent-research-tools) once, then install only the plugin you want.

```text
/plugin marketplace add K56-y/agent-research-tools
/plugin install startup-domains@k56-research
```

Start a new session and try `/startup-domains:domain-availability Suggest names for North Pine, free preview only`. No wallet or API key is bundled. No hooks or background jobs run on installation. Only use public names, URLs or tickers for hosted lookups. Paid reports require a separate wallet and explicit approval. Some linked pages contain disclosed affiliate links.


## Checking just one .com?

[Check .com availability and renewal pricing for free](https://mcp-domain-intel.qdtns53.workers.dev/com?via=skill-readme). This rate-limited browser form is for people. It queries Cloudflare Registrar and shows a timestamp and a three-year estimate for standard registrations. No wallet needed. A result does not reserve the name. If it is taken, follow the alternatives link to compare 12 ideas.

## Check one .com for free via MCP

For a public ASCII .com, use Streamable HTTP MCP at https://mcp-domain-intel.qdtns53.workers.dev/mcp and call check_com_availability with {"domain":"example.com"}. Replace the example with the requested name. This sends one name to Cloudflare Registrar. Report status, checkedAt and any standard first-year and renewal prices. A quota limit or failed lookup means unknown. No reservation is made. Stop after a single lookup unless the user requests alternatives. Never switch to a paid check automatically.

## Compare renewal costs before buying

[Open the free three-year calculator](https://mcp-domain-intel.qdtns53.workers.dev/company?via=skill-readme#costs). A $2 first year with $24 renewals costs $50 over three years. A $14 flat annual price costs $42. These are examples. Enter two quotes in the same currency to compare them locally. No account, wallet or payment is needed.

## Try this task

> Preview domain names for North Pine. Show me the spelling and all 12 candidates. Check the x402 quote without paying. Ask before spending up to 0.05 USDC total. After approval, rank available names by the cost of registration plus one renewal. Show the timestamp. Do not buy a domain.

## Add the skill

Review the [instructions](skills/domain-availability/SKILL.md) first. This repository contains Markdown only. It does not install a wallet or handle keys.

```sh
npx skills add K56-y/domain-availability-skill --skill domain-availability
```

Use an existing x402 v2 client such as [Coinbase Wallet MCP](https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/wallet-mcp). For an MCP client connected to [Domain Intel](https://mcp-domain-intel.qdtns53.workers.dev/agents), the tools are `suggest_company_domains` and `check_company_domains`. Both take `{"company":"North Pine"}`.

## Inspect the service without paying

```sh
curl -fsS 'https://mcp-domain-intel.qdtns53.workers.dev/api/company/ideas?company=North%20Pine&via=github'
curl -i 'https://mcp-domain-intel.qdtns53.workers.dev/api/company/availability?company=North%20Pine&via=github'
```

The first response lists ten extensions and two .com variants. The second returns HTTP 402 and a payment challenge. Plain curl sends no payment. Use public names only because URLs may be logged.

## What a paid check covers

- One completed report costs 0.05 USDC even if no names are available. The operator of this repository provides the paid service.
- Read `items[].status` and compare `pricing.firstYear` and `pricing.renewal` within each currency. Premium, restricted and unsupported names are separate from standard availability.
- Missing DNS records do not establish availability. Results reflect [Cloudflare Registrar](https://developers.cloudflare.com/api/registrar/registrations/methods/check/) eligibility at check time. Recheck before buying. No reservation, trademark review or registration is included.
- If a payment response is interrupted, check the receipt before any retry. Never provide a private key or recovery phrase.
