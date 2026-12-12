# Employment Counsel Plugin

In-house employment law workflows for UK practice: hiring review, termination review, policy drafting, handbook updates, jurisdiction-aware employment law Q&A. Built around a jurisdictional footprint learned at cold-start — the plugin knows which nations you operate in (England & Wales, Scotland, Northern Ireland) and what's different about each.

## Install

Add `employment-legal-uk` from the Claude plugin directory, or add the `uk-agents/uk-legal-plugins` marketplace and install `employment-legal-uk` from it as described in Claude Code's [plugin install guide](https://code.claude.com/docs/en/plugins/install).

**Every output is a draft for attorney review — cited, flagged, and gated — not a legal conclusion.** The plugin does the work: reads the documents, applies your playbook, finds the issues, drafts the memo. A lawyer reviews, verifies, and decides. Citations are tagged by source so you know which ones came from a research tool and which ones need checking. Privilege markers are applied conservatively so nothing waives by accident. Consequential actions — filing, sending, executing — are gated behind explicit confirmation.

## Who this is for

| Role | Primary workflows |
|---|---|
| **Employment counsel** | Termination review, policy drafting, wage/hour analysis |
| **HR business partners** | Hiring review, handbook questions, first-line wage/hour Q&A |
| **GC** | Escalation recipient for high-risk terms and RIFs |

## First run: cold-start

Asks which nations and countries you have employees in (E&W/Scotland/NI and international), reads your handbook and three recent termination memos, builds a jurisdiction-aware escalation table.

```
/employment-legal-uk:cold-start-interview
```

Your configuration is stored at `~/.claude/plugins/config/uk-legal-plugins/employment-legal-uk/CLAUDE.md` and survives plugin updates.

## Prerequisites

- **Persistent data path.** The leave register, investigation logs, and expansion trackers are written to `~/.claude/plugins/config/uk-legal-plugins/employment-legal-uk/`, a version-independent path that survives plugin updates. These files contain privileged and sensitive personnel information — make sure that directory is backed up and access-controlled.
- **Legal research access.** Skills in this plugin intentionally do not store substantive legal rules (salary thresholds, restrictive-covenant enforceability, final-pay timing, release consideration periods, country-specific employment frameworks, etc.). Every jurisdiction-specific rule is researched and cited at the time of review. Make sure the session has access to the research tools you rely on (web search, internal legal research integrations, team reference materials).
- **Outside counsel.** No country-specific or jurisdiction-specific legal advice is produced without outside counsel engagement on any close call or new jurisdiction.

## Skills

| Skill | Does |
|---|---|
| `/employment-legal-uk:cold-start-interview` | Cold-start interview — learns jurisdictional footprint + escalation rules from handbook + term memos |
| `/employment-legal-uk:hiring-review` | Offer letter + restrictive covenant review, jurisdiction check |
| `/employment-legal-uk:termination-review` | Termination review with high-risk flag detection |
| `/employment-legal-uk:policy-drafting [topic]` | Draft a policy with jurisdiction supplements where needed (E&W/Scotland/NI) |
| `/employment-legal-uk:wage-hour-qa [question]` | Wage/hour or general employment Q&A, jurisdiction-aware |
| `/employment-legal-uk:worker-classification` | Classify a proposed worker engagement and flag misclassification gaps |
| `/employment-legal-uk:expansion-kickoff [country]` | Kick off international expansion planning for a new country |
| `/employment-legal-uk:expansion-update [country]` | Update an in-progress expansion tracker |
| `/employment-legal-uk:investigation-open` | Open a new internal investigation matter |
| `/employment-legal-uk:investigation-add` | Add documents, interview notes, or observations to an open investigation |
| `/employment-legal-uk:investigation-query` | Ask questions against an open investigation log |
| `/employment-legal-uk:investigation-memo` | Draft or update the privileged investigation memo |
| `/employment-legal-uk:investigation-summary` | Draft an audience-specific summary from the investigation memo |
| `/employment-legal-uk:leave-tracker` | Check open leaves for deadline alerts and required decisions |
| `/employment-legal-uk:log-leave` | Add a new leave to the leave register |
| `/employment-legal-uk:matter-workspace` | Manage matter workspaces (multi-client private practice only) — new, list, switch, close, none |
| **handbook-updates** | Diff proposed changes against current handbook, flag state supplement impact |

Reference skills `internal-investigation` and `international-expansion` carry the detailed frameworks and templates — the per-mode skills above load them as needed.

## Interactive skills vs. scheduled agents

The skills above run when you invoke them — for when you're working a matter. The agents below run on a schedule — for what moves while you're not looking:

| Agent | What it watches | Default cadence |
|---|---|---|
| **leave-tracker** | Open leaves with hard legal deadlines — SML, SPL, SAL, ShPL, Parental Bereavement Leave, EqA s.20 long-term sickness; fires decision-point alerts before deadlines are missed | Weekly (Monday) |

## How it learns

Your practice profile at `~/.claude/plugins/config/uk-legal-plugins/employment-legal-uk/CLAUDE.md` isn't static — it improves as you use the plugin. Skills tell you when an output used a default you should tune. You can re-run setup, edit the file directly, or tell a skill to record a new position.

## Notes

- Jurisdiction awareness is the whole point. The plugin knows Scotland uses different redundancy pay tables, Northern Ireland has a separate industrial tribunal system, and England & Wales is the default framework.
- Termination review is NOT a replacement for the conversation with HR and the manager. It's a checklist that catches the thing everyone forgot.
- Wage/hour Q&A cites the rule but flags close calls for human review. Classification decisions have consequences.

## Data and privacy

This plugin has no hooks, scripts or telemetry. Research lookups go to the MCP servers in `.mcp.json`; third-party connectors are used only if you connect them. Your practice profile and outputs stay on your machine. See the [privacy policy](https://github.com/uk-agents/uk-legal-plugins/blob/main/PRIVACY.md).
