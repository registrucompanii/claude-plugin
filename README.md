# Registru Companii for Claude

A Claude plugin marketplace with one plugin,
[`registru-companii`](plugins/registru-companii/README.md): the hosted
[Registru Companii](https://registrucompanii.ro) MCP connector plus five
research skills for Romanian companies (supplier check, due diligence,
new-company prospects, market overview, tender opportunities). The data comes
from official public registers: trade register, tax and VAT status, annual financial statements,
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

## Data about people: sources, legal basis, opt-out

Some answers include personal data that appears in a business context: the
names of a company's shareholders and administrators, and the business contact
channels (phone, email, website) on file for an active company.

- **Sources:** the Trade Register (ONRC open data on data.gov.ro), ANAF (the
  phone a company declared at fiscal registration), the company's own website,
  and public business listings such as Google Places.
- **Legal basis:** legitimate interest, Article 6(1)(f) GDPR (checking
  suppliers and customers, due diligence, business prospecting), under a
  legitimate interest assessment with data minimisation. Contact details are
  shown only for active companies.
- **Opt out:** anyone listed can object or ask for removal at
  https://registrucompanii.ro/support/data-rights or by email to
  contact@registrucompanii.ro. Approved removals apply to the website and to
  this server alike.
- **Details:** https://registrucompanii.ro/legal/privacy

## Support

support@registrucompanii.ro
