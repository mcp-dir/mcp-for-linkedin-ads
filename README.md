# MCP for LinkedIn ads (LinkedIn Marketing API)

### Your LinkedIn ad accounts inside Claude, ChatGPT and AI agents, with preview and confirm on every change (waitlist)

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by LinkedIn. LinkedIn is a trademark of LinkedIn Corporation, named only to identify the ad platform.

Bring your own LinkedIn ad accounts into Claude, ChatGPT, Cursor or your own agent through LinkedIn's official Marketing API, signing in with LinkedIn (no password on mcp.ai). Your agent reads campaign groups, campaigns and ads, reports impressions, clicks, cost, website conversions, lead form leads, engagement and video views for any period, pauses or turns things on and changes daily or total budgets. Every change shows a preview and runs only after you confirm. **Access is opening through a waitlist** at [mcp.ai/linkedin_ads](https://mcp.ai/linkedin_ads) while we test with the first ad accounts.

- 📊 **Reports**: impressions, clicks, landing page clicks, cost, website conversions, lead form leads, engagement and video views, by account, campaign group, campaign or ad, for any period
- 🧭 **Account structure**: campaign groups, campaigns and ads with budget, bid, format, serving and review status
- ⏯️ **Pause/activate**: campaign groups, campaigns or ads, with preview and confirm
- 💰 **Budgets**: daily or total, in the account currency, with current vs new before you confirm
- 🏢 **Many ad accounts**: one LinkedIn sign-in covers every account where you have a role (agencies)
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

> ⏳ **Waitlist:** access is opening gradually. Join at [mcp.ai/linkedin_ads](https://mcp.ai/linkedin_ads); the steps below work once your account is enabled.

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for LinkedIn ads` and **URL** `https://api.mcp.ai/p_linkedin_ads`.

### Cursor

[➕ Install MCP for LinkedIn ads in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=linkedin_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9saW5rZWRpbl9hZHMifQ==)

### VS Code (Copilot Chat)

[➕ Install MCP for LinkedIn ads in VS Code](vscode:mcp/install?name=linkedin_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_linkedin_ads%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_linkedin_ads
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much did I spend on LinkedIn Ads in the last 30 days and how many leads did each campaign bring?
Which LinkedIn campaign has the lowest cost per lead this month?
Pause the LinkedIn campaigns with no leads in the last 14 days
```

---

## 8 tools available

| Tool | Description |
|---|---|
| `linkedin_ads_list_accounts` | List the LinkedIn ad accounts connected to this MCP: id, name, currency, the user's role and whether it is a test account. |
| `linkedin_ads_get_account` | Details of a connected LinkedIn ad account: name, status, currency, type, reference organization and whether it is a test account. |
| `linkedin_ads_list_campaign_groups` | List campaign groups of the ad account: id, name, status, total budget, run schedule and objective. |
| `linkedin_ads_list_campaigns` | List campaigns of the ad account: id, name, campaign group, status, objective, daily and total budget, bid, cost type, format and run schedule. |
| `linkedin_ads_list_creatives` | List creatives (the ads) of the ad account: id, campaign, intended and serving status, review status and content reference. |
| `linkedin_ads_get_report` | Performance report (LinkedIn ad analytics) by account, campaign group, campaign or creative: impressions, clicks, landing page clicks, cost in the account currency, website conversions, lead form leads, engagements an… |
| `linkedin_ads_update_status` | Turn campaign groups, campaigns or creatives ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `linkedin_ads_update_budget` | Change the daily and/or total budget of campaigns, or the total budget of campaign groups, in the ad account currency. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a LinkedIn product?**
No. It's an independent MCP.AI connector that uses LinkedIn's official advertising API, with LinkedIn's own sign-in. LinkedIn is a trademark of LinkedIn Corporation, named only to identify the platform, with no affiliation, sponsorship or endorsement.

**Is it available yet?**
It's on a waitlist while we test with the first accounts. Join it at mcp.ai/linkedin_ads and we'll let you know when it opens for you.

**Does it create campaigns or ads?**
No. It reads campaign groups, campaigns, ads and reports, pauses or turns them on and changes budgets. Creating campaigns and ads stays in Campaign Manager.

**Which role do I need on the ad account?**
Any role to read. To pause, turn on or change budgets: Account Manager, Campaign Manager or Creative Manager (or Billing Admin).

**How much does it cost?**
Free for 10 calls or 24 hours. Then US$5.90 per connected ad account per month (R$ 29,90 in Brazil). Your ad spend is still billed by LinkedIn.

**Can the AI change my budget on its own?**
No. Before pausing, turning on or changing a budget, the agent shows what will change (old and new amount) and only applies it with your confirmation.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [linkedin_ads@mcp.ai](mailto:linkedin_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-linkedin-ads/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_linkedin_ads` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
