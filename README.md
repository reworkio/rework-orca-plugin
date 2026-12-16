# REWORK Proof and Scan for Orca

An [Orca](https://orca.dev) plugin that gives the agents Orca launches two MCP
servers:

- **rework-proof** checks a REWORKIO certificate or credential: whether
  REWORKIO issued it, whether it has been changed, and what it does and does
  not prove.
- **rework-scan** checks an n8n, Make or Zapier workflow export for keys and
  tokens before it is shared.

## Install

Find "REWORK Proof and Scan" in Orca's plugin directory and install it. Orca
asks you to approve it first. The two servers then appear in Settings, MCP
servers, under From plugins, where you choose the agents and workspaces each
one is on for.

Both run on your computer through `npx`, so Node.js must be installed:

```
npx -y @reworkdigital.io/rework-proof-mcp
npx -y @reworkio/rework-scan mcp
```

## What it sends

- **rework-scan** reads the file or text you give it on your computer and
  sends nothing anywhere.
- **rework-proof** sends what you ask it to check (a certificate ID or link,
  or a credential) to REWORKIO's API, and nothing else.

The plugin holds no keys and asks for no sign-in.

## The agent skills

Orca plugins cannot carry agent skills yet. For the two REWORK skills (the
agent names itself in commits, and scans workflow exports before handover),
run this inside the repository you build in:

```
npx @reworkio/operator-kit init
```

The guide is at
[reworkio.com/docs/building-with-ai-agents](https://reworkio.com/docs/building-with-ai-agents).

## Licence

MIT. See [LICENSE](LICENSE).
