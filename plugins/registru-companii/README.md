# Registru Companii plugin for Claude

Research Romanian companies from official public registers inside Claude:
check a supplier, write a due diligence report, build a prospect list of newly
registered companies, size up a sector or county, or find open public
tenders that fit a company. The plugin connects the hosted Registru Companii
MCP server and adds five ready-made research skills.

You need a Registru Companii account. What each question costs depends on your
plan.

## What it contains

| Part | What it does |
|---|---|
| Connector `registrucompanii` | The hosted Registru Companii MCP server. Read-only: it never changes anything. You sign in with your Registru Companii account; no key is stored in the plugin. |
| Skill `supplier-check` | A verdict on whether a company is safe to work with: status, VAT, insolvency, court cases, recent changes, each with its date. |
| Skill `due-diligence` | A structured report: identity, red flags, financial trend, history, litigation, public contracts. |
| Skill `new-company-prospects` | Companies newly registered in a county and activity (CAEN code), as a prospect table. |
| Skill `market-overview` | Size of a sector or county: companies, turnover, profit, employees, largest players, new registrations, insolvencies. |
| Skill `tender-opportunities` | Open public tenders that fit a company, judged against what it does, has sold and can carry, with the requirements quoted from each notice; also what buyers plan to buy next, and a short repeated check for new ones. |

Every skill follows the server's spending rules: it asks you which company you
mean when a name matches several, asks before running company tools for more
than 10 companies, and ends with what the answer cost.

## Getting started

Add the plugin from its marketplace, then connect the Registru Companii
connector when Claude asks you to sign in. Skills run on their own when a
question fits, or you can call one by name. The marketplace page has the setup
steps for each Claude app.

## What the plugin runs, sends and stores

- It runs no local code and has no hooks or scripts.
- The skills are instructions for Claude. The only service they call is the
  Registru Companii connector, and only with what your question needs: company
  names, CUIs, counties, CAEN codes, dates, and for tenders the words or CPV
  codes you give.
- Sign-in uses your Registru Companii account. The access token is held by
  your Claude app, never in these files.
- The plugin stores nothing. Registru Companii's privacy policy, linked from
  the plugin listing, describes how your account data is handled.

## Data about people: sources, legal basis, opt-out

Some answers include personal data that appears in a business context: the
names of a company's shareholders and administrators, and the business contact
channels (phone, email, website) on file for an active company.

- **Sources:** the Trade Register (ONRC open data), ANAF (the phone a company
  declared at fiscal registration), the company's own website, and public
  business listings such as Google Places.
- **Legal basis:** legitimate interest, Article 6(1)(f) GDPR (checking
  suppliers and customers, due diligence, business prospecting), under a
  legitimate interest assessment with data minimisation. Contact details are
  shown only for active companies.
- **Opt out:** anyone listed can object or ask for removal through the data
  rights page of the Registru Companii website, linked from its privacy
  policy. Approved removals apply to the website and to this server alike.

## Support

Contact details are on the Registru Companii website and in the marketplace
page of this plugin.
