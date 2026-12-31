---
name: fsome-enrichment
description: Fill in missing data about people and companies the user already has, using FSOME. Use when the user has emails, LinkedIn profiles, names with a company, or company websites, and wants titles, emails, mobiles or company facts added.
---

# Enrich people and companies

## Access

Three ways in, use the first one that is available:

1. **MCP tools** named `search_contacts`, `find_company` and so on: the FSOME MCP server is connected. Nothing to set up.
2. **The `fsome` command**: check with `fsome auth status`. If there is no key, ask the user to run `fsome auth login`.
3. **The REST API** at `https://fsome.com/api/v2` with the header `Authorization: Bearer $FSOME_API_KEY`.

Keys are made at https://fsome.com/my-account#api-keys (read scope). Never print a key, never put one in a URL, a file or a chat message. No account yet: the 7-day trial at https://fsome.com includes 1,000 contacts.

## What can be matched

| You have | Person | Company |
|---|---|---|
| Work email | yes | no |
| LinkedIn URL | yes, a profile | yes, a company page |
| Full name and company domain | yes | no |
| Website domain | no | yes |

A name alone cannot be matched. Ask for the company or its website.

## Examples

```bash
fsome contacts enrich --email jane@example.com
fsome contacts enrich --linkedin https://www.linkedin.com/in/jane-doe-example
fsome contacts enrich --name "Jane Doe" --domain example.com
fsome companies enrich --domain example.com
```

With MCP: `enrich_contacts` for people, `find_company` and then `get_company` for companies.

With the API: `POST /api/v2/contacts/enrich` or `POST /api/v2/companies/enrich`. Send `"allow_empty": true` and "no match" comes back as `"found": false` instead of an error.

## Lists

1. Remove duplicates and rows without a usable value first.
2. Try three rows and show the user the result.
3. Then do the rest, one request per row. Stay under 10 requests a second.
4. Report how many were found and how many were not. Leave the cells of rows without a match empty. Never guess an email or a phone number.

## Credits

Each contact, company or signal record that is returned uses one credit of the user's plan. Counting is free, and an empty answer is free. So: count first, tell the user the number, then fetch only what they need. Ask before fetching more than 100 records.

A row without a match costs nothing.

API documentation: https://fsome.com/api-docs
