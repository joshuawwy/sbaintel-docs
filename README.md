# SBAIntel

SBAIntel ranks every active SBA 7(a) lender and 504 CDC (2,488) by 6-digit NAICS, state and actual loan size, built from the official SBA 7(a) and 504 FOIA files as of Sep 30, 2026. For example, 105 lenders fund Texas HVAC contractors, and 37 of them lend at $1M-$3M. It also shows seasoned FY2010-FY2023 charge-off rates for every SBA franchise code (7,271): Fantastic Sams, for one, had 24 of 66 loans charged off.

## What [SBAIntel](https://sbaintel.com) does

- SBAIntel ranks every active SBA 7(a) lender and 504 CDC (2,488) by 6-digit NAICS, state and actual loan size; e.g. 105 lenders fund Texas HVAC contractors, 37 of them at $1M-$3M.
- Seasoned FY2010-FY2023 charge-off rates for every SBA franchise code (7,271), e.g. Fantastic Sams 24 of 66 loans charged off.
- Free CSV shortlist (25 rows); Pro exports 5,000-row CSV and Excel; Team 10,000 rows, 5 seats, signed HTTPS webhooks.
- Quarterly SBA FOIA release alerts by email on watched lenders and franchises, e.g. "Live Oak shows 832 new SBA 7(a) approvals ($915.6M) after Jun 30, 2026".
- Data: official SBA 7(a) and 504 FOIA files, as of Sep 30, 2026, refreshed automatically when SBA publishes a new release.
- Team alerts post straight into a Slack channel through a Slack incoming webhook.

## Connect SBAIntel to Claude, ChatGPT, or Gemini via MCP

An AI assistant such as Claude, ChatGPT or Gemini can connect to the MCP server at sbaintel.com/mcp over OAuth 2.1 and run the same lender match, for example the lenders funding Texas HVAC contractors at $1M-$3M.

- **MCP Endpoint:** `https://sbaintel.com/mcp`
- **Agent Setup Guide:** [https://sbaintel.com/agents](https://sbaintel.com/agents)
- **Live Web App:** [https://sbaintel.com](https://sbaintel.com)

## Why we built it this way

The data refreshes automatically when SBA publishes a new FOIA release, and watched lenders and franchises get quarterly alerts by email, such as "Live Oak shows 832 new SBA 7(a) approvals ($915.6M) after Jun 30, 2026". The free plan exports a 25-row CSV shortlist; Pro exports 5,000-row CSV and Excel; Team exports 10,000 rows, has 5 seats and posts alerts to signed HTTPS webhooks or a Slack channel. Try it at [sbaintel.com](https://sbaintel.com).
