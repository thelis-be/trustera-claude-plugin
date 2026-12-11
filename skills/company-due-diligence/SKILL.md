---
name: company-due-diligence
description: Assess whether a company is reliable before working with it, using Trustera. Use when the user asks if a supplier, customer, partner or prospect can be trusted, wants a company check, a KYB or due-diligence summary, its financial health, its score, or whether it appears on a sanctions list.
---

# Company due diligence with Trustera

Use the tools of the Trustera connector to give a sourced, balanced view of one company. Answer in the user's language.

## 1. Identify the company

Call `search_companies` with what the user gave: a name, a registration number or a VAT number. Add `country` or `postalCode` when the user mentioned them.

- One clear match: continue with its `countryCode` and `registrationNumber`.
- Several plausible matches (homonyms, branches, a dissolved predecessor): show them briefly with locality, legal form, status and main activity, and ask which one. Don't guess.
- No match: say so, suggest a registration or VAT number, and retry with `includeInactive: true` if the company may have been dissolved.

## 2. Gather the facts

For the chosen company, call these tools with the same `country` and `registrationNumber`:

1. `get_company_profile`: identity, status, legal situation, activities, registered office.
2. `get_reliability_score`: score, category, confidence and the factors behind the score, each with the points it adds or takes.
3. `get_financials`: annual accounts, ratios and degradations of the latest year.
4. `get_legal_and_compliance`: legal events and sanctions or warnings screening.

If the user only asked one question (for example "is it on a sanctions list?"), call only the tools that answer it.

## 3. Write the assessment

Structure the answer as:

- **Identity**: name, country, number, legal form, status, and the source extract date.
- **Reliability score**: score and category, the confidence level, and the two or three factors that weigh most.
- **Financial health**: the trend over the available years (equity, result, liquidity) and any degradation.
- **Legal and compliance**: legal events with their dates and sources, and the screening result.
- **Points to check**: what is missing or uncertain, and what the user should verify themselves.
- A link to the company page returned by the profile tool.

## Rules that keep the assessment accurate

- Cite the source and date of every fact the tools return.
- A missing amount means "not published", never zero. No annual accounts is not a negative signal by itself.
- A low confidence means little data is available, not a high risk. Say both the score and the confidence.
- Follow `categoryStatus`: state the category only when it is `Definitive`, add "with reservations" when `Reserved`; when `Indicative` or `Insufficient` give the score as indicative only and say the data is insufficient for a reliability category.
- A legal event is a procedure or a publication, never a conviction.
- A screening match with status `Potential` or `ToReview` is an automatic name similarity to verify. Only `Confirmed` is a confirmed match. `FalsePositive` and `Resolved` matches don't count against the company.
- Don't turn the score into a recommendation to sign or refuse. Present the facts and the points of attention; the decision stays with the user.
- If a tool says the account needs a Premium subscription, relay the message and its link.

## Watching the company

Offer to add the company to the user's watch list with `add_to_watchlist` so its changes raise alerts. Call it only after the user agrees.
