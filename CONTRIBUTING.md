# Contributing

Thank you for helping improve this plugin.

## What lives here

- `.claude-plugin/plugin.json` and `.mcp.json`: the plugin manifest and the connection to the Trustera MCP server.
- `skills/`: instructions that tell the assistant how to use the Trustera tools and read their results.
- `assets/`: the plugin icon.

The Trustera MCP server and its tools are not part of this repository. To change what a tool returns, open an issue instead.

## Guidelines

- Write everything in English.
- Keep skills short and factual. Each rule should prevent a concrete mistake, such as reading a missing amount as zero or presenting a name similarity as a confirmed sanction.
- Refer to tools and parameters by their exact names, in backticks.
- Never commit real personal data, credentials or tokens.
- Update `CHANGELOG.md` and bump `version` in the manifest following Semantic Versioning.

## Pull requests

1. Fork the repository and create a branch.
2. Test your change by installing the plugin locally and running the prompts it affects.
3. Open a pull request that describes the change and how you tested it.

By contributing, you agree that your contributions are licensed under the MIT License.
