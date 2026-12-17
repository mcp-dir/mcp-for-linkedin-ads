---
name: mcp-for-linkedin-ads
description: Manage the user's own LinkedIn ad accounts (LinkedIn Marketing API): performance reports for any period (linkedin_ads_get_report), accounts/campaign groups/campaigns/creatives (linkedin_ads_list_*, linkedin_ads_get_account), pause/activate (linkedin_ads_update_status) and budgets (linkedin_ads_update_budget). Writes need the user's explicit confirmation: show the preview (old vs new) and apply only after they agree. Amounts are in the account currency. Remote server at https://api.mcp.ai/p_linkedin_ads (access opens through the waitlist at mcp.ai/linkedin_ads).
---

# MCP for LinkedIn ads — REST API skill

Você tem acesso à **MCP for LinkedIn ads** REST API na MCP.AI.

> Traga as suas contas de anúncio do LinkedIn para o Claude, ChatGPT, Cursor ou o seu agente pela Marketing API oficial do LinkedIn, entrando com o login do próprio LinkedIn (sem senha na mcp.ai). O agente lê grupos, campanhas e anúncios, traz impressões, cliques, custo, conversões no site, leads de formulário, engajamento e visualizações de vídeo de qualquer período, pausa ou ativa e muda o orçamento diário ou total. Toda mudança mostra uma prévia e só roda depois da sua confirmação. **O acesso abre por lista de espera** em [mcp.ai/linkedin_ads](https://mcp.ai/linkedin_ads) enquanto testamos com as primeiras contas de anúncio.

## Base URL

```
https://api.mcp.ai/api/linkedin_ads
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/linkedin_ads/get/account \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/linkedin_ads/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (8)

#### `linkedin_ads_get_account`

Dados da conta: status, moeda, tipo e página da empresa. _(POST /api/linkedin_ads/get/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_get_report`

Relatório por conta, grupo, campanha ou anúncio: impressões, cliques, custo, conversões, leads, engajamento e vídeo, por período. _(POST /api/linkedin_ads/get/report)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Não | account, campaign_group, campaign (default) or creative. (account, campaign_group, campaign, creative) |
| `start_date` | string | Não | YYYY-MM-DD. Default: 7 days ago. |
| `end_date` | string | Não | YYYY-MM-DD, inclusive. Default: yesterday. |
| `by_day` | boolean | Não |  |
| `metrics` | string[] | Não | Override metrics, e.g. ["impressions","clicks","costInLocalCurrency","oneClickLeads","approximateMemberReach"]. |
| `campaign_ids` | string[] | Não |  |
| `campaign_group_ids` | string[] | Não |  |
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_list_accounts`

Contas de anúncio do LinkedIn conectadas (id, nome, moeda, seu papel). _(POST /api/linkedin_ads/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_list_campaign_groups`

Grupos de campanhas com status, orçamento total e período. _(POST /api/linkedin_ads/list/campaign/groups)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_group_ids` | string[] | Não |  |
| `status` | string[] | Não | Filter by status, e.g. ["ACTIVE","PAUSED"]. (ACTIVE, PAUSED, ARCHIVED, COMPLETED, CANCELED, DRAFT, PENDING_DELETION, REMOVED) |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_list_campaigns`

Campanhas com objetivo, orçamento diário e total, lance, formato e status. _(POST /api/linkedin_ads/list/campaigns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_group_ids` | string[] | Não | Only campaigns of these campaign groups (numeric ids). |
| `campaign_ids` | string[] | Não |  |
| `status` | string[] | Não | Filter by status, e.g. ["ACTIVE","PAUSED"]. (ACTIVE, PAUSED, ARCHIVED, COMPLETED, CANCELED, DRAFT, PENDING_DELETION, REMOVED) |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_list_creatives`

Anúncios (criativos) com status de veiculação e de revisão. _(POST /api/linkedin_ads/list/creatives)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_ids` | string[] | Não | Numeric campaign ids. |
| `status` | string[] | Não |  (ACTIVE, PAUSED, DRAFT, ARCHIVED, CANCELED, PENDING_DELETION, REMOVED) |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_update_budget`

Muda o orçamento diário ou total, mostrando o valor antigo e o novo e esperando a sua confirmação. _(POST /api/linkedin_ads/update/budget)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign, campaign_group) |
| `items` | object[] | Sim |  |
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

#### `linkedin_ads_update_status`

Ativa ou pausa grupos, campanhas ou anúncios, depois que você confirma. _(POST /api/linkedin_ads/update/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign_group, campaign, creative) |
| `ids` | string[] | Sim | Numeric ids (creatives also accept the full urn:li:sponsoredCreative URN). |
| `status` | string | Sim |  (ACTIVE, PAUSED) |
| `account` | string | Não | Which connected LinkedIn ad account (id or name) when there is more than one. See linkedin_ads_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_linkedin_ads` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
