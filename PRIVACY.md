# Privacy policy — UK Legal Plugins

_Last updated: 14 December 2026_

This policy covers the plugins in the `uk-legal-plugins` marketplace
(ai-governance-legal-uk, commercial-legal-uk, corporate-legal-uk,
employment-legal-uk, ip-legal-uk, law-student-uk, legal-clinic-uk,
litigation-legal-uk, privacy-legal-uk, product-legal-uk and
regulatory-legal-uk), published by uk-agents.

## What the plugins themselves do

The plugins are Markdown skills, agent definitions and JSON configuration. They
contain no executable code, no hooks, no local MCP servers, no analytics and no
telemetry. They do not send anything to uk-agents.

The plugins store your settings locally. The `cold-start-interview` skill writes
your practice profile to
`~/.claude/plugins/config/uk-legal-plugins/<plugin>/CLAUDE.md`, and a shared
`company-profile.md` beside it. Registers, logs and matter files that skills
create are written under the same folder or to paths you choose. They stay on
your machine unless you move them.

## Connectors (MCP servers)

Each plugin's `.mcp.json` lists remote MCP servers. Claude calls one of them
only when a skill needs it, and the request carries what Claude sends as tool
arguments (for example, a search term, a case name, a statute reference or a
company number). Do not put client-confidential detail in a search you would not
type into the public source the server reads from.

### Servers operated by uk-agents

| Server | URL | What it reads |
|---|---|---|
| UK Legal | `https://uk-legal-mcp.fly.dev/mcp` | Public sources: TNA Find Case Law, legislation.gov.uk, Hansard, Bills, Votes, Committees, HMRC guidance; OSCOLA parsing |
| GOV.UK | `https://govuk-mcp.fly.dev/mcp` | Public GOV.UK content and postcode lookup |
| UK Due Diligence | `https://uk-due-diligence-mcp.fly.dev/mcp` | Public registers: Companies House, Charity Commission, HM Land Registry, The Gazette, sanctions lists |

These servers are hosted on Fly.io. They receive your tool arguments and the
standard connection data any web server sees (IP address, time, user agent).
Their request logs record the client IP address, time and response status, and
the name and version of the AI client application (for example "claude-ai");
they also keep per-tool call counts for reliability monitoring. Tool arguments
and results are not written to logs. The servers need no account, do not ask
for personal data, and do not sell or share request data. Operational logs are
kept only as long as needed to run and secure the service and are not used to
identify users.

### Third-party servers

Some plugins also list servers run by other companies: Slack, Google Drive, Box,
DocuSign, Ironclad, iManage, Definely and Solve Intelligence. They connect only
if you sign in to them, and each one's own privacy policy and your agreement with
that provider govern the data it handles.

## Claude

Your conversations with Claude are governed by Anthropic's privacy policy and
your Claude plan's terms, not by this policy.

## Contact

Questions or requests: open an issue at
<https://github.com/uk-agents/uk-legal-plugins/issues>.
