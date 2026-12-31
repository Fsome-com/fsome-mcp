---
name: fsome-signals
description: Find buying signals with FSOME, meaning funding rounds, acquisitions, investments, leadership changes and company news. Use when the user asks who raised money, who was acquired, who joined or left as an executive, or wants a reason to contact a company now.
---

# Funding, acquisitions, leadership changes and news

## Access

Three ways in, use the first one that is available:

1. **MCP tools** named `search_contacts`, `find_company` and so on: the FSOME MCP server is connected. Nothing to set up.
2. **The `fsome` command**: check with `fsome auth status`. If there is no key, ask the user to run `fsome auth login`.
3. **The REST API** at `https://fsome.com/api/v2` with the header `Authorization: Bearer $FSOME_API_KEY`.

Keys are made at https://fsome.com/my-account#api-keys (read scope). Never print a key, never put one in a URL, a file or a chat message. No account yet: the 7-day trial at https://fsome.com includes 1,000 contacts.

## Which table

| Question | Table | Useful filters |
|---|---|---|
| Who raised money? | `funding_rounds` | `investment_types` (`seed`, `series_a`), `announced_within`, `amount_usd`, `company_countries` |
| Who bought whom? | `acquisitions` | `acquirer_name`, `acquiree_name`, `announced_within`, `price_usd` |
| What did an investor back? | `investments` | `investor_name`, `lead_only`, `announced_within` |
| Who joined or left? | `leadership_changes` | `changes` (`joined`, `left`), `title`, `changed_within`, `company_countries` |
| What was written about it? | `news` | `title`, `publisher`, `company_id`, `published_within` |

The `..._within` filters take `past30`, `past90`, `past1y`, `past2y` or `past5y`. For a shorter period use a date range, such as `"announced": {"from": "2026-12-01"}`. The `fsome` command also accepts `--within past7`.

## Examples

```bash
fsome funding search --type series_a --within past7 --country "United States"
fsome leadership search --change joined --title "chief revenue" --within past30
fsome acquisitions search --within past30 --limit 50
```

With MCP: `search_funding_rounds`, `search_acquisitions`, `search_investments`, `search_news`, and `get_company_events` for everything about one company.

## From a signal to a person

1. Take `company_id` from the signal.
2. Get the people: `get_company_contacts`, `fsome companies contacts <id> --level vp`, or `POST /api/v2/companies/{id}/contacts`.
3. Give the user the person and the reason to write, with the date of the event.

## Watching for new records

Send the same search with a `feed` name. FSOME remembers what it delivered: later calls return only newer records, each charged once. The last batch is repeated, free, until there is a newer one, so skip ids you have already handled.

## Credits

Each contact, company or signal record that is returned uses one credit of the user's plan. Counting is free, and an empty answer is free. So: count first, tell the user the number, then fetch only what they need. Ask before fetching more than 100 records.

API documentation: https://fsome.com/api-docs
