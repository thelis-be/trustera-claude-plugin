---
name: watchlist-review
description: Review the companies an organization watches in Trustera and their recent alerts. Use when the user asks what changed among their suppliers or customers, which watched companies need attention, for a summary of their Trustera alerts, or to start watching a company.
---

# Watch list review with Trustera

Use the Trustera connector to summarize what changed among the companies the user's organization watches. Answer in the user's language.

## Recent changes

1. Call `list_alerts`. Use `status: "New"` when the user asks what is new; otherwise leave it empty to see recent alerts of every status.
2. Group the alerts by company, most important first: confirmed sanctions, legal procedures, score drops, negative equity, then the rest.
3. For each company, say what changed, when, and why it matters, in one or two lines.
4. When an alert needs more context, use the company's `countryCode` and `registrationNumber` with `get_reliability_score`, `get_financials` or `get_legal_and_compliance`.

## The watch list

Call `list_watchlist` to show the watched companies with their score, category and group. It returns one page at a time (`total` gives the number of companies; ask for the next `page` when needed) and can search by name or number (`query`). When the user asks which companies need attention, call it with `sort: "score_asc"` to get the lowest scores first, and look at the recent important alerts.

## Adding a company

To watch a new company, identify it first with `search_companies` and confirm the right one with the user if there are homonyms. Then call `add_to_watchlist`. Add a company only when the user asked for it.

## Rules

- Cite the date of each alert and the source of each fact.
- A screening match with status `Potential` or `ToReview` is an automatic similarity to verify, not a confirmed sanction.
- A legal event is a procedure or publication, never a conviction.
- Alerts are managed in the Trustera web app: point the user there to mark them as seen, resolved or ignored.
- If a tool says the account needs a Premium subscription, relay the message and its link.
