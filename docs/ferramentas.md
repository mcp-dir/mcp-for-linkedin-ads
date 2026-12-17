# Ferramentas

MCP for LinkedIn ads expõe 8 ferramentas.

### 1. `linkedin_ads_list_accounts`
**Input**: `account` (opcional)

List the LinkedIn ad accounts connected to this MCP: id, name, currency, the user's role and whether it is a test account.

### 2. `linkedin_ads_get_account`
**Input**: `account` (opcional)

Details of a connected LinkedIn ad account: name, status, currency, type, reference organization and whether it is a test account.

### 3. `linkedin_ads_list_campaign_groups`
**Input**: `campaign_group_ids` (opcional), `status` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional)

List campaign groups of the ad account: id, name, status, total budget, run schedule and objective.

### 4. `linkedin_ads_list_campaigns`
**Input**: `campaign_group_ids` (opcional), `campaign_ids` (opcional), `status` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional)

List campaigns of the ad account: id, name, campaign group, status, objective, daily and total budget, bid, cost type, format and run schedule.

### 5. `linkedin_ads_list_creatives`
**Input**: `campaign_ids` (opcional), `status` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional)

List creatives (the ads) of the ad account: id, campaign, intended and serving status, review status and content reference.

### 6. `linkedin_ads_get_report`
**Input**: `level` (opcional), `start_date` (opcional), `end_date` (opcional), `by_day` (opcional), `metrics` (opcional), `campaign_ids` (opcional), `campaign_group_ids` (opcional), `account` (opcional)

Performance report (LinkedIn ad analytics) by account, campaign group, campaign or creative: impressions, clicks, landing page clicks, cost in the account currency, website conversions, lead form leads, engagements an…

### 7. `linkedin_ads_update_status`
**Input**: `level`, `ids`, `status`, `account` (opcional)

Turn campaign groups, campaigns or creatives ON (ACTIVE, starts spending) or OFF (PAUSED).

### 8. `linkedin_ads_update_budget`
**Input**: `level`, `items`, `account` (opcional)

Change the daily and/or total budget of campaigns, or the total budget of campaign groups, in the ad account currency.

## Prompts de exemplo

```
Quanto gastei no LinkedIn Ads nos últimos 30 dias e quantos leads cada campanha trouxe?
Qual campanha do LinkedIn tem o menor custo por lead este mês?
Pause as campanhas do LinkedIn sem nenhum lead nos últimos 14 dias
```
