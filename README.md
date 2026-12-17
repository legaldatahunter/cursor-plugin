# Legal Data Hunter for Cursor

<img src="assets/logo-512.png" alt="Legal Data Hunter logo" width="96" height="96">

The Legal Data Hunter plugin for Cursor connects the agent to the [Legal Data Hunter](https://legaldatahunter.com) MCP server and bundles seven legal research skills.

## What Legal Data Hunter is

Legal Data Hunter is a worldwide open-source legal database: search laws, court decisions and official doctrine, each linked to its official source.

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

## Pricing

There's a free tier; see current plans at https://legaldatahunter.com/pricing.

## For reviewers

Anyone can create a free account ("Sign in or create your account") with GitHub, Google, Microsoft, SSO or email.

Reviewers can sign up for free at https://legaldatahunter.com/login with no card required, or email zach@legaldatahunter.com if they would like a dedicated test account or extra credits.

## Links

- Privacy Notice: https://legaldatahunter.com/privacy
- Website Terms of Use: https://legaldatahunter.com/terms

## Skills source

The skills come from [`legaldatahunter/skills`](https://github.com/legaldatahunter/skills) at commit [`84781bdbc57127f39d4085ca31123c8edcceb5eb`](https://github.com/legaldatahunter/skills/commit/84781bdbc57127f39d4085ca31123c8edcceb5eb) (MIT). Document, jurisdiction and source counts were removed from the bundled copies.

## License

[MIT](LICENSE) © 2026 Legal Data Hunter, Inc.
