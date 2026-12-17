# Instalação rápida

MCP for LinkedIn ads é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_linkedin_ads`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

> ⏳ **Lista de espera:** o acesso está abrindo aos poucos. Entre na lista em [mcp.ai/linkedin_ads](https://mcp.ai/linkedin_ads); os passos abaixo funcionam quando a sua conta for liberada.

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `MCP for LinkedIn ads` / `https://api.mcp.ai/p_linkedin_ads`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "linkedin_ads": { "type": "http", "url": "https://api.mcp.ai/p_linkedin_ads" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=linkedin_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9saW5rZWRpbl9hZHMifQ==)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "linkedin_ads": { "url": "https://api.mcp.ai/p_linkedin_ads" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=linkedin_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_linkedin_ads%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "linkedin_ads": { "type": "http", "url": "https://api.mcp.ai/p_linkedin_ads" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_linkedin_ads
```

Dúvidas? [linkedin_ads@mcp.ai](mailto:linkedin_ads@mcp.ai)
