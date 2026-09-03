---
name: notafiscal-mcp
description: Skill da REST API do Nota Fiscal na MCP.AI: 6 endpoints em /api/notafiscal. Emita e gerencie notas fiscais de serviço (NFS-e) conversando com o agente, hospedado pela plataforma, sem você precisar de conta na nfe.io. Conecte seu CNPJ + certificado A1 e emita, consulte, baixe (PDF/XML) e cancele NFS-e. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Nota Fiscal — REST API skill

Você tem acesso à **Nota Fiscal** REST API na MCP.AI.

> Emita e gerencie notas fiscais de serviço (NFS-e) conversando com o agente, hospedado pela plataforma, sem você precisar de conta na nfe.io. Conecte seu CNPJ + certificado A1 e emita, consulte, baixe (PDF/XML) e cancele NFS-e.

## Base URL

```
https://api.mcp.ai/api/notafiscal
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
curl -X POST https://api.mcp.ai/api/notafiscal/baixar/nfse \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"invoice_id":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/notafiscal/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (6)

#### `notafiscal_baixar_nfse`

Retorna os links de PDF (DANFSe) e XML de uma NFS-e emitida. _(POST /api/notafiscal/baixar/nfse)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `company` | string | Não | Quando há mais de uma empresa conectada: company_id ou CNPJ. Veja notafiscal_empresas. |
| `invoice_id` | string | Sim | Id da NFS-e. |
| `invoice_ids` | string[] | Não | Bulk mode: multiple values for invoice_id |

#### `notafiscal_cancelar_nfse`

Cancela uma NFS-e emitida (IRREVERSÍVEL, sujeito ao prazo de cancelamento do município). _(POST /api/notafiscal/cancelar/nfse)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `company` | string | Não | Quando há mais de uma empresa conectada: company_id ou CNPJ. Veja notafiscal_empresas. |
| `invoice_id` | string | Sim | Id da NFS-e a cancelar. |
| `invoice_ids` | string[] | Não | Bulk mode: multiple values for invoice_id |

#### `notafiscal_consultar_nfse`

Consulta o status/detalhe de uma NFS-e emitida, por invoice_id. _(POST /api/notafiscal/consultar/nfse)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `company` | string | Não | Quando há mais de uma empresa conectada: company_id ou CNPJ. Veja notafiscal_empresas. |
| `invoice_id` | string | Sim | Id da NFS-e (retornado na emissão/listagem). |
| `invoice_ids` | string[] | Não | Bulk mode: multiple values for invoice_id |

#### `notafiscal_emitir_nfse`

Emite uma NFS-e (nota fiscal de serviço) para uma empresa conectada. _(POST /api/notafiscal/emitir/nfse)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `company` | string | Não | Quando há mais de uma empresa conectada: company_id ou CNPJ. Veja notafiscal_empresas. |
| `nfse` | string | Sim | Corpo da NFS-e como JSON string (schema nfe.io serviceinvoices). |
| `external_id` | string | Não | Chave de idempotência para evitar nota duplicada. |
| `external_ids` | string[] | Não | Bulk mode: multiple values for external_id |

#### `notafiscal_empresas`

Lista as empresas (CNPJs) conectadas a este install e a situação de cada uma (company_id, razão social, município, validade do certificado). _(POST /api/notafiscal/empresas)_

#### `notafiscal_listar_nfse`

Lista as NFS-e emitidas por uma empresa (paginado). _(POST /api/notafiscal/listar/nfse)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `company` | string | Não | Quando há mais de uma empresa conectada: company_id ou CNPJ. Veja notafiscal_empresas. |
| `page_count` | number | Não | Itens por página. |
| `page_index` | number | Não | Página (0-based). |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_notafiscal` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
