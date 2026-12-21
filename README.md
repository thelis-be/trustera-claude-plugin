<img src="./.claude-plugin/icon.png" alt="Trustera logo" width="96" height="96">

# Trustera for Claude

Check how reliable a company is without leaving Claude. Trustera assesses companies from the official sources of their country (business registers, filed annual accounts, official gazettes) and from sanctions and warnings lists (EU, UN, OFAC, FSMA, AMF, ESMA).

This plugin connects Claude to your Trustera account and teaches Claude how to read Trustera data carefully: citing sources and dates, telling a confirmed sanction apart from an automatic name similarity, and never reading a missing amount as zero.

## What it contains

- **Trustera connector** (remote MCP server at `https://trustera-insights.com/mcp`) with these tools:
  - `search_companies`: find a company by name, registration number or VAT number
  - `get_company_profile`: official identity, status, activities and registered office
  - `get_reliability_score`: explainable 0-100 score with its confidence and factors
  - `get_financials`: annual accounts, ratios and degradations
  - `get_legal_and_compliance`: legal events and sanctions screening
  - `list_watchlist`, `list_alerts`: your organization's watched companies and alerts
  - `add_to_watchlist`: start watching a company (the only tool that changes data)
- **Skill `company-due-diligence`**: a sourced assessment of one supplier, customer or partner.
- **Skill `watchlist-review`**: a summary of what changed among the companies you watch.

## Requirements

- A Trustera account with a **Premium** subscription. Without Premium, the tools return a message with a link to the subscription page.
- On Team and Enterprise plans, an Owner adds the Trustera connector for the organization first.

## Use it

1. Install the plugin, then open its **Connectors** tab and connect Trustera.
2. Sign in to Trustera in the window that opens and approve the access for Claude.
3. Ask Claude, for example:
   - "Can I trust ACME SA as a supplier?"
   - "Check the VAT number BE0403170701."
   - "What changed among the companies we watch this week?"
   - "Watch this company for me."

To disconnect Claude, open **Integrations > AI assistants** in Trustera. Access is revoked immediately.

## Data

The plugin itself runs nothing on your machine and stores nothing. Claude sends your requests (company names, registration or VAT numbers, optional filters) only to the Trustera server at `trustera-insights.com`, signed in with your own account through OAuth. Trustera returns public company data and your organization's watch list and alerts. `add_to_watchlist` adds a company to your organization's watch list. No other service receives data.

## Support

Questions and issues: open an issue in this repository or contact Trustera through [trustera-insights.com](https://trustera-insights.com). To report a security issue, follow [SECURITY.md](SECURITY.md).

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
