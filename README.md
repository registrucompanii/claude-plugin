# Registru Companii for Claude

A Claude plugin marketplace with one plugin,
[`registru-companii`](plugins/registru-companii/README.md): the hosted
[Registru Companii](https://registrucompanii.ro) MCP connector plus four
research skills for Romanian companies (supplier check, due diligence,
new-company prospects, market overview). The data comes from official public
registers: trade register, tax and VAT status, annual financial statements,
Monitorul Oficial, insolvency notices, court cases and public procurement.

## Install

In Claude Code:

```bash
claude plugin marketplace add registrucompanii/claude-plugin
claude plugin install registru-companii@registru-companii
```

The first tool call opens a Registru Companii sign-in (OAuth). Any account
works; what the tools return depends on its plan. See
[registrucompanii.ro](https://registrucompanii.ro) for plans.

The connector on its own is also available in Claude's connector directory and
at `https://api.registrucompanii.ro/public/mcp` for any MCP client.

## Support

support@registrucompanii.ro
