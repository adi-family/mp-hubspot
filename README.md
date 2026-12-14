# HubSpot MCP

Connect ADI agents and assistants to [HubSpot](https://developers.hubspot.com/mcp) through HubSpot's official remote Model Context Protocol (MCP) server. Search and summarize CRM contacts, companies, deals, tickets, and engagement history.

| kind | name | what it is |
| --- | --- | --- |
| mcp | `hubspot` | HubSpot's official Streamable HTTP MCP server (`https://mcp.hubspot.com`) |

## What it does

- **CRM lookup** — Search contacts, companies, deals, and tickets across your HubSpot portal.
- **Pipeline & deal prep** — Summarize open deals, recent engagements, and account context.
- **Account insights** — Pull structured CRM fields and associations into agent workflows.

## Install it

```sh
adi-mono marketplace install adi/hubspot
```

This registers the `hubspot` MCP server definition (`https://mcp.hubspot.com`, Streamable HTTP transport) in your ADI MCP store.

Attach it to any ADI agent in **Settings → Agents** or via CLI:

```sh
adi-mono agents save <your-agent> --mcp hubspot
```

Verify the server definition:

```sh
adi-mono mcp show hubspot
```

## Authentication

- **Transport**: Streamable HTTP (`https://mcp.hubspot.com`)
- **Auth**: OAuth 2.1 with PKCE — sign in with your HubSpot account and select the portal to connect.

## Verify

Once connected and authenticated, try asking your agent:

> "Summarize my open HubSpot deals closing this month."

## Links

- Official MCP documentation: https://developers.hubspot.com/mcp
