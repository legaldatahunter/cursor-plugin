# Legal Data Hunter for Cursor

<img src="assets/logo-512.png" alt="Legal Data Hunter logo" width="96" height="96">

The Legal Data Hunter plugin for Cursor connects the agent to the [Legal Data Hunter](https://legaldatahunter.com) MCP server and bundles seven legal research skills.

## What Legal Data Hunter is

Legal Data Hunter is a worldwide open-source legal database. It holds 90M+ laws, judgments and doctrine documents from 236 jurisdictions:

- 70.4M court decisions
- 14.7M laws and regulations
- 5.45M official doctrine texts
- 2,553 official sources

Figures are as of 1 December 2026. Every result links to its official source.

Legal Data Hunter assists with legal work but does not provide legal advice. Have a qualified professional review the output.

## What's in the plugin

- **Hosted MCP server**: `mcp.json` points Cursor at `https://legaldatahunter.com/mcp` (remote HTTP, OAuth sign-in).
- **Seven skills** in `skills/`. They load on demand when a request matches.

| Skill | Use it for |
|---|---|
| `legal-research` | General legal research: statutes, case law, official doctrine, single or multi-jurisdiction questions, memo-style answers |
| `legal-citations` | Citation discipline: verified inline links, no invented URLs, Sources section |
| `resolve-citation` | Turning one citation or informal reference (ECLI, CELEX, article, docket number) into the exact document and a verified URL |
| `cross-border-comparison` | Side-by-side comparison of how several jurisdictions treat the same question |
| `multi-issue-memo` | Long-form memo that resolves each enumerated sub-issue with its own statute and leading case |
| `legal-risk-assessment` | Severity × likelihood scoring per jurisdiction and escalation to outside counsel |
| `install-legal-data-hunter` | Installing and verifying the MCP server from inside the agent |

## Setup in Cursor

**From the marketplace:** install Legal Data Hunter from the Cursor marketplace once listed.

**Test locally:** copy this repository folder into `~/.cursor/plugins/local/`, then restart Cursor or run **Developer: Reload Window**.

```bash
cp -r cursor-plugin ~/.cursor/plugins/local/legal-data-hunter
```

**Sign in:** on the first tool call, a browser window opens. Sign in with GitHub, Google, Microsoft, SSO or email (OAuth). No API key is needed.

**Clients without OAuth:** you can instead send an API key in a header, `Authorization: Bearer YOUR_API_KEY`. See the [connect guide](https://legaldatahunter.com/connect).

## Free tier

Prices from the live site on 8 December 2026.

- $0, no card required
- 20 searches/calls a day (up to 600 per 30 days)
- Up to 60 requests a minute

Free calls and searches may be used to improve the service.

## Paid plans

Prices from the live site on 8 December 2026. Launch pricing: keep your current rate while your subscription remains active. Paid plans have zero query retention.

### Lawyers and legal professionals

Details: https://legaldatahunter.com/pricing/lawyers

| Plan | Price | Usage | Rate limit | Team pricing |
|---|---|---|---|---|
| Professional | $20/month billed $240 annually, or $29/month billed monthly | 5,000 searches a month per seat | Up to 300 req/min | $17/user/month annually, $24/user/month monthly |
| Professional Plus | $69/month billed $828 annually, or $99/month billed monthly | 25,000 searches a month per seat | Up to 600 req/min | About $62/user/month annually, $89/user/month monthly |
| Institutional | Custom, from $3,000/month on an annual agreement | Custom | Custom | Custom |

### Developers and legal tech

Details: https://legaldatahunter.com/pricing/developers

| Plan | Price | Usage | Rate limit |
|---|---|---|---|
| Developer Pro | $69/month billed $828 annually, or $99/month billed monthly | 100,000 calls a month; top-ups $1.00 per 1,000 calls | Up to 600 req/min |
| Scale | From $499/month | 600,000 calls a month | Up to 1,000 req/min |
| Data licence | From $3,000/month, annual contract | Custom | Custom |

## For reviewers

Anyone can create a free account at https://legaldatahunter.com/login ("Sign in or create your account") with GitHub, Google, Microsoft, SSO or email. No card is required.

**[Placeholder for Zach to confirm: whether to offer Cursor's reviewers a dedicated test account or extra credits.]**

## Links

- Privacy Notice: https://legaldatahunter.com/privacy
- Website Terms of Use: https://legaldatahunter.com/terms
- Docs: https://legaldatahunter.com/docs
- Connect guide: https://legaldatahunter.com/connect
- Support: https://legaldatahunter.com/support

## Skills source

The skills are bundled unchanged from [`legaldatahunter/skills`](https://github.com/legaldatahunter/skills) at commit [`84781bdbc57127f39d4085ca31123c8edcceb5eb`](https://github.com/legaldatahunter/skills/commit/84781bdbc57127f39d4085ca31123c8edcceb5eb) (MIT).

## License

[MIT](LICENSE) © 2026 Legal Data Hunter, Inc.
