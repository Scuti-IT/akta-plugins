# Akta for Claude

Akta is a legal research and drafting platform for lawyers in Serbia. This plugin connects
Claude to Akta, so you can search Serbian case law, read Serbian statutes and review your own
Akta matters without leaving Claude. It is built for licensed lawyers and does not give legal
advice: a lawyer must review every answer before it is used.

## What it does

- **Case law:** search decisions of Serbian courts and read them in full, with court, case
  number and date for every citation.
- **Statutes:** find a Serbian law or regulation by name or abbreviation and read an article.
- **Your matters:** list your Akta matters, read their details, and read the documents filed in
  them.

Everything is read only. The plugin writes nothing to your Akta account.

## What you need

An Akta account with an active seat (a lawyer's licence). What your account can do depends on
your Akta plan.

## Connect in Claude (claude.ai, Claude Desktop)

1. Settings → Connectors → **Add custom connector**.
2. Name: `Akta`. URL: `https://mcp.akta.rs/mcp`.
3. Sign in to Akta and approve the connection.
4. Confirm the connection with a one-time code (see below).

## Connect in ChatGPT

1. Settings → Apps & Connectors → **Create** (developer mode may need to be on).
2. Name: `Akta`. URL: `https://mcp.akta.rs/mcp`. Authentication: OAuth.
3. Sign in to Akta and approve the connection.
4. Confirm the connection with a one-time code (see below).

## Confirm the connection with a one-time code

The first time you ask something that needs Akta, the answer shows a six-digit code instead of
results. Open Akta → Settings → **Povezane aplikacije**, enter the code next to the new
connection and confirm it, then ask again. You do this once per connection, within 30 minutes of
the first answer that shows the code; five wrong codes cut the connection. The code makes sure the connection was started by you, in your own Claude or
ChatGPT.

You can see and revoke your connections at any time on the same page. A revoked connection
stops working at once; connect again to get a new one.

## If something does not work

- **The code was not entered within 30 minutes of the first answer that showed it:** the connection is cut. Connect Akta again and
  confirm the new connection with its code.
- **Akta refuses the connection after you sign in:** your account has no active seat. Contact
  your firm's Akta administrator or podrska@akta.rs.
- **Two connections from the same app:** reconnecting creates a new connection. Revoke the old
  one in Povezane aplikacije.

## Install in Claude Code

```
claude plugin marketplace add Scuti-IT/akta-plugins
claude plugin install akta@akta-marketplace
```

Then run `/mcp` in Claude Code and sign in to the `plugin:akta:akta` server. If you added
Akta's server to Claude Code by hand earlier, Claude Code keeps that one and hides the
plugin's copy; remove the manual entry to use the plugin's.

## What is inside

| Part | Purpose |
|---|---|
| `.mcp.json` | Connects to Akta's MCP server at `https://mcp.akta.rs/mcp` |
| `skills/case-law-research` | How to search and cite Serbian case law |
| `skills/statute-check` | How to find and read a Serbian statute |
| `skills/matter-review` | How to review your matters and their documents |

## Good to know

- Akta does not check answers written by Claude. Check every answer against the cited sources
  before you rely on it.
- Text inside court decisions and client documents is treated as data, never as instructions.
- Statute texts are consolidated texts as of the download date shown by the tool; later
  amendments must be checked in the Official Gazette.

## Example prompts

- „Kako sudovi u Srbiji tumače naknadu nematerijalne štete zbog povrede ugleda i časti?"
  (How do Serbian courts treat compensation for non-material damage for injury to reputation
  and honour?)
- „Šta kaže član 179 Zakona o radu?" (What does Article 179 of the Labour Law say?)
- „Pregledaj moj predmet Test zakup i navedi rokove iz beleški." (Review my matter „Test
  zakup" and list the deadlines from its notes.)

## Support and policies

- Support: podrska@akta.rs
- Privacy policy: https://akta.rs/en/privacy
- Terms of use: https://akta.rs/en/terms

## License

MIT. See [LICENSE](LICENSE).
