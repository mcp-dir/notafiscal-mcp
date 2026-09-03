# Ferramentas

Nota Fiscal expõe 6 ferramentas.

### 1. `notafiscal_empresas`
**Input**: nenhum input

Lista as empresas (CNPJs) conectadas a este install e a situação de cada uma (company_id, razão social, município, validade do certificado).

### 2. `notafiscal_emitir_nfse`
**Input**: `company` (opcional), `nfse`, `external_id` (opcional), `external_ids` (opcional)

Emite uma NFS-e (nota fiscal de serviço) para uma empresa conectada.

### 3. `notafiscal_consultar_nfse`
**Input**: `company` (opcional), `invoice_id`, `invoice_ids` (opcional)

Consulta o status/detalhe de uma NFS-e emitida, por invoice_id.

### 4. `notafiscal_listar_nfse`
**Input**: `company` (opcional), `page_count` (opcional), `page_index` (opcional)

Lista as NFS-e emitidas por uma empresa (paginado).

### 5. `notafiscal_baixar_nfse`
**Input**: `company` (opcional), `invoice_id`, `invoice_ids` (opcional)

Retorna os links de PDF (DANFSe) e XML de uma NFS-e emitida.

### 6. `notafiscal_cancelar_nfse`
**Input**: `company` (opcional), `invoice_id`, `invoice_ids` (opcional)

Cancela uma NFS-e emitida (IRREVERSÍVEL, sujeito ao prazo de cancelamento do município).

## Prompts de exemplo

```
Emita uma NFS-e de R$1.500 de consultoria para o CNPJ do cliente X
Liste as últimas NFS-e que emiti este mês
Baixe o PDF e o XML da nota XYZ
```
