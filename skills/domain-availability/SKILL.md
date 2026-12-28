---
disable-model-invocation: true
name: domain-availability
description: Preview 12 free domain ideas for a public brand. Optionally check the full list at Cloudflare Registrar and compare three-year costs for 0.05 USDC total on Base via x402.
---

# Find an available company domain

Start free. Use public names only. Hosted URLs may be logged. For expiry dates use RDAP. This skill does not register domains, verify trademarks or identify a company's official website.

## Free preview

Use plain HTTP GET https://mcp-domain-intel.qdtns53.workers.dev/api/company/ideas?company=North%20Pine&via=github
Replace North%20Pine with the URL-encoded public name in Latin letters or kana. For kanji ask for the intended reading. Alternatively call suggest_company_domains with {"company":"North Pine"} using the requested name. Show the normalized label and all 12 names. Suggestions are unchecked (status not_checked). Stop if the spelling is wrong or the user only needs ideas. Never infer availability from missing DNS.

## Check one .com for free via MCP

If the user wants one public ASCII .com, skip the list and call check_com_availability with {"domain":"example.com"} over Streamable HTTP MCP at https://mcp-domain-intel.qdtns53.workers.dev/mcp
Replace the example with the requested domain. This sends one name to Cloudflare Registrar. Report status, checkedAt and any standard first-year and renewal prices. A quota limit or failed lookup means unknown. Stop after a single lookup unless the user requests alternatives. Never switch to a paid check automatically.

## Check the quote without spending

Use Coinbase Wallet MCP probe_x402_response or an unsigned HTTP GET on https://mcp-domain-intel.qdtns53.workers.dev/api/company/availability?company=North%20Pine&via=github
Substitute the same encoded name. Expect HTTP 402. Require x402 v2 exact, network eip155:8453, USDC 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913, amount 50000 atomic units (0.05 USDC total), recipient 0xc8Dbb8dB40F111675D9E2c4863A5b48Ff0194e0e. Reject mismatches or redirects. Never ask for keys or send funds directly.

## One optional paid check

Show the company name, recipient and total price. One completed report checks all 12 at Cloudflare Registrar for 0.05 USDC total, even if zero names are available. Require explicit permission before paying. If approved, use the existing x402 wallet for one GET to that exact URL with a 0.05 USDC limit. Do not also pay via the equivalent check_company_domains MCP tool. Stop on error. If the connection drops after signing, inspect the wallet receipt. Never retry automatically.

## Return a shortlist

1. Match items to the 12 previewed names. Show checkedAt and source. Group premium, restricted, unsupported and unavailable separately. Unavailable includes reserved names. If no standard options qualify, say so and stop.
2. Use shortlist for standard available names only. Show domain, currency, firstYear, renewal and threeYearEstimate. Three years means first year plus two renewals at today's rate. For older reports without shortlist, use items with status available and complete pricing. Compute pricing.firstYear + 2 × pricing.renewal as decimal amounts.
3. Compare within each currency, lowest estimate first. Break ties by shorter label, then domain. Respect any required extension. Highlight the lowest-cost option and, if different, the cheapest exactLabel match. An exact match keeps the normalized brand before the dot.

## Leave registration to the user

If requested, offer the first-party humanReview.url as an optional link. It pre-fills the free preview form and offers a three-year cost calculator. It does not transfer the paid report. Some links are ads. Do not open referral links or submit orders. No name is reserved. This is a Cloudflare Registrar snapshot. Recheck eligibility, first-year price and renewals at the chosen registrar before buying.
