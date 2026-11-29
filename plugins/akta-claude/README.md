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

An Akta account. The first time Claude uses an Akta tool, it asks you to sign in to Akta and
approve the connection. You can see and revoke connections at any time in Akta, under
Settings → Povezane aplikacije. What your account can do depends on your Akta plan.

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
