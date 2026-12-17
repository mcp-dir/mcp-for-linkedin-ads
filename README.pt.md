# MCP for LinkedIn ads

### As suas contas de anúncio do LinkedIn dentro do Claude, ChatGPT e agentes de IA, com prévia e confirmação em toda mudança (lista de espera)

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso do LinkedIn. LinkedIn é marca de LinkedIn Corporation, citada só para identificar a plataforma de anúncios.

Traga as suas contas de anúncio do LinkedIn para o Claude, ChatGPT, Cursor ou o seu agente pela Marketing API oficial do LinkedIn, entrando com o login do próprio LinkedIn (sem senha na mcp.ai). O agente lê grupos, campanhas e anúncios, traz impressões, cliques, custo, conversões no site, leads de formulário, engajamento e visualizações de vídeo de qualquer período, pausa ou ativa e muda o orçamento diário ou total. Toda mudança mostra uma prévia e só roda depois da sua confirmação. **O acesso abre por lista de espera** em [mcp.ai/linkedin_ads](https://mcp.ai/linkedin_ads) enquanto testamos com as primeiras contas de anúncio.

- 📊 **Relatórios**: impressões, cliques, cliques na página, custo, conversões no site, leads de formulário, engajamento e vídeo, por conta, grupo, campanha ou anúncio, em qualquer período
- 🧭 **Estrutura da conta**: grupos, campanhas e anúncios com orçamento, lance, formato, status de veiculação e de revisão
- ⏯️ **Pausar/ativar**: grupos, campanhas ou anúncios, com prévia e confirmação
- 💰 **Orçamento**: diário ou total, na moeda da conta, com atual × novo antes de confirmar
- 🏢 **Várias contas**: um login do LinkedIn libera todas as contas em que você tem papel (agências)
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

> ⏳ **Lista de espera:** o acesso está abrindo aos poucos. Entre na lista em [mcp.ai/linkedin_ads](https://mcp.ai/linkedin_ads); os passos abaixo funcionam quando a sua conta for liberada.

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for LinkedIn ads` e **URL** `https://api.mcp.ai/p_linkedin_ads`.

### Cursor

[➕ Instalar MCP for LinkedIn ads no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=linkedin_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9saW5rZWRpbl9hZHMifQ==)

### VS Code (Copilot Chat)

[➕ Instalar MCP for LinkedIn ads no VS Code](vscode:mcp/install?name=linkedin_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_linkedin_ads%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_linkedin_ads
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto gastei no LinkedIn Ads nos últimos 30 dias e quantos leads cada campanha trouxe?
Qual campanha do LinkedIn tem o menor custo por lead este mês?
Pause as campanhas do LinkedIn sem nenhum lead nos últimos 14 dias
```

---

## 8 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `linkedin_ads_list_accounts` | List the LinkedIn ad accounts connected to this MCP: id, name, currency, the user's role and whether it is a test account. |
| `linkedin_ads_get_account` | Details of a connected LinkedIn ad account: name, status, currency, type, reference organization and whether it is a test account. |
| `linkedin_ads_list_campaign_groups` | List campaign groups of the ad account: id, name, status, total budget, run schedule and objective. |
| `linkedin_ads_list_campaigns` | List campaigns of the ad account: id, name, campaign group, status, objective, daily and total budget, bid, cost type, format and run schedule. |
| `linkedin_ads_list_creatives` | List creatives (the ads) of the ad account: id, campaign, intended and serving status, review status and content reference. |
| `linkedin_ads_get_report` | Performance report (LinkedIn ad analytics) by account, campaign group, campaign or creative: impressions, clicks, landing page clicks, cost in the account currency, website conversions, lead form leads, engagements an… |
| `linkedin_ads_update_status` | Turn campaign groups, campaigns or creatives ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `linkedin_ads_update_budget` | Change the daily and/or total budget of campaigns, or the total budget of campaign groups, in the ad account currency. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto do LinkedIn?**
Não. É um conector independente da MCP.AI que usa a API oficial de anúncios do LinkedIn, com o login do próprio LinkedIn. LinkedIn é marca de LinkedIn Corporation, citada só para identificar a plataforma, sem afiliação, patrocínio nem endosso.

**Já está disponível?**
Está em lista de espera enquanto testamos com as primeiras contas. Entre na lista em mcp.ai/linkedin_ads e avisamos quando abrir para você.

**Cria campanhas ou anúncios?**
Não. Lê grupos, campanhas, anúncios e relatórios, pausa ou ativa e muda orçamento. Criar campanha e anúncio continua no Campaign Manager.

**Preciso de qual papel na conta de anúncio?**
Para ler, qualquer papel. Para pausar, ativar ou mudar orçamento, Account Manager, Campaign Manager ou Creative Manager (ou Billing Admin).

**Quanto custa?**
Grátis por 10 chamadas ou 24 horas. Depois, R$ 29,90 por conta de anúncio conectada por mês (US$ 5,90 fora do Brasil). O gasto com anúncios continua sendo cobrado pelo LinkedIn.

**A IA pode mexer no meu orçamento sozinha?**
Não. Antes de pausar, ativar ou mudar orçamento, o agente mostra o que vai mudar (valor antigo e novo) e só aplica com a sua confirmação.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [linkedin_ads@mcp.ai](mailto:linkedin_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-linkedin-ads/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_linkedin_ads` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
