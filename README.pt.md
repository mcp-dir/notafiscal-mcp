# Nota Fiscal

### Nota Fiscal para Claude, ChatGPT e agentes de IA

Emita e gerencie notas fiscais de serviço (NFS-e) conversando com o agente, hospedado pela plataforma, sem você precisar de conta na nfe.io. Conecte seu CNPJ + certificado A1 e emita, consulte, baixe (PDF/XML) e cancele NFS-e.

- 📊 **6 ferramentas**
- ✏️ **Leitura e escrita**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Nota Fiscal` e **URL** `https://api.mcp.ai/p_notafiscal`.

### Cursor

[➕ Instalar Nota Fiscal no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=notafiscal&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9ub3RhZmlzY2FsIn0=)

### VS Code (Copilot Chat)

[➕ Instalar Nota Fiscal no VS Code](vscode:mcp/install?name=notafiscal&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_notafiscal%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_notafiscal
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Emita uma NFS-e de R$1.500 de consultoria para o CNPJ do cliente X
Liste as últimas NFS-e que emiti este mês
Baixe o PDF e o XML da nota XYZ
```

---

## 6 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `notafiscal_empresas` | Lista as empresas (CNPJs) conectadas a este install e a situação de cada uma (company_id, razão social, município, validade do certificado). |
| `notafiscal_emitir_nfse` | Emite uma NFS-e (nota fiscal de serviço) para uma empresa conectada. |
| `notafiscal_consultar_nfse` | Consulta o status/detalhe de uma NFS-e emitida, por invoice_id. |
| `notafiscal_listar_nfse` | Lista as NFS-e emitidas por uma empresa (paginado). |
| `notafiscal_baixar_nfse` | Retorna os links de PDF (DANFSe) e XML de uma NFS-e emitida. |
| `notafiscal_cancelar_nfse` | Cancela uma NFS-e emitida (IRREVERSÍVEL, sujeito ao prazo de cancelamento do município). |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: nfe.io, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_notafiscal`.


---

## Suporte

- 📧 [notafiscal@mcp.ai](mailto:notafiscal@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/notafiscal-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_notafiscal` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
