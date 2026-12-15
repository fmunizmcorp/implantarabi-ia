# Rotas — Faturamento (29 operações)

> **Fonte:** Swagger oficial https://api.rabisistemas.com.br/external-docs/ (snapshot `spec/openapi-2026-12-15.json`) · **Conferido em:** 2026-12-15
> **Vale para:** produção (Swagger publicado em 2026-12-15) · **Kit:** v0.4.1

> Arquivo **gerado** por `ferramentas/rabi_api/gerar_rotas.py` — não edite à mão; rode `python3 ferramentas/rabi_api/atualizar_spec.py` para atualizar. Toda rota pode responder também `401` (chave rejeitada), `403` (chave sem a permissão) e `503` (falha ao validar a chave) — ver [convenções](../convencoes.md) e [chave e token](../chave-e-token.md).

## Operações

- `GET /faturamento/guias`
- `GET /faturamento/guias/buscar-por-numero-guia`
- `GET /faturamento/guias/pacientes`
- `GET /faturamento/guias/info-extras/{guiaMae}/{guiaFilha}`
- `GET /faturamento/guias/valores-atualizados/{guiaMae}/{guiaFilha}`
- `GET /faturamento/guias/conversoes-convenio/{guiaMae}/{guiaFilha}/{convenioId}`
- `GET /faturamento/guias/{guiaMae}/filhas`
- `GET /faturamento/guias/servico/{guiaFilha}`
- `GET /faturamento/guias/valores-atendimento/{atendimentoId}`
- `PUT /faturamento/guias/{servicoAtendimentoId}`
- `PUT /faturamento/guias/{guiaMae}/confirmar`
- `GET /faturamento/divergencias`
- `POST /faturamento/divergencias/{numeroGuiaMae}/faturar-diferenca`
- `GET /faturamento/recebimento`
- `GET /faturamento/recebimento/opcoes`
- `GET /faturamento/recebimento/{id}/eventos`
- `POST /faturamento/recebimento/registrar`
- `POST /faturamento/recebimento/devolver`
- `GET /faturamento/glosas`
- `POST /faturamento/glosas`
- `POST /faturamento/glosas/itens`
- `GET /faturamento/glosas/decisao/status`
- `GET /faturamento/glosas/decisao/motivos`
- `GET /faturamento/glosas/guia/{guiaMae}`
- `GET /faturamento/glosas/status`
- `GET /faturamento/glosas/motivos`
- `PUT /faturamento/glosas/produto`
- `PUT /faturamento/glosas/taxa`
- `PUT /faturamento/glosas/servico`

### `GET /faturamento/guias`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias)
- **Resumo:** Listar todas as guias em pré-faturamento

**Respostas:**
- `200` Lista de guias (nota: a rota interna usa `items`, normalizado pra `dados` nesta API) — campos: `dados`, `total`, `page`, `pageSize`, `totalPages`; item de `dados`: `atendimentoId`, `servicoAtendimentoId`, `dataAtendimento`, `paciente`, `colaborador`, `convenio`, `unidade`, `tipoGuia`, `preFaturado`, `guiaMae`, `guiaFilha`, `status`, `statusId`, `statusServico`, `statusServicoId`, `numeroLote`, `valor`, `glosa`

### `GET /faturamento/guias/buscar-por-numero-guia`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-buscar-por-numero-guia](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-buscar-por-numero-guia)
- **Resumo:** Buscar guia pelo número
- **Descrição:** **O parâmetro de query é `numero`, não `numeroGuia`** — e é obrigatório.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `numero` | query | string | **sim** |  |

**Respostas:**
- `200` Envelope de lista padrão, mesmo sendo uma busca por número específico (pode casar mais de um registro). — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `atendimentoId`, `servicoAtendimentoId`, `dataAtendimento`, `paciente`, `colaborador`, `convenio`, `unidade`, `tipoGuia`, `preFaturado`, `guiaMae`, `guiaFilha`, `guiaFilhaDatas`, `status`, `statusId`, `statusServico`, `statusServicoId`, `numeroLote`, `valor`, `glosa`, `numeroBuscado`
- `400` Parâmetro 'numero' é obrigatório

### `GET /faturamento/guias/pacientes`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-pacientes](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-pacientes)
- **Resumo:** Listar pacientes com pré-faturamento pendente
- **Descrição:** Limitado a 50 por padrão.

**Respostas:**
- `200` Lista de pacientes — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `id`, `nome`

### `GET /faturamento/guias/info-extras/{guiaMae}/{guiaFilha}`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-info-extras-guiamae-guiafilha](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-info-extras-guiamae-guiafilha)
- **Resumo:** Informações extras da guia
- **Descrição:** Payload grande — dados cadastrais completos de paciente/convênio, autorização, e a composição de serviço/produtos/taxas (originais e convertidos pelo convênio). Valores monetários aqui já em reais.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaMae` | path | string | **sim** |  |
| `guiaFilha` | path | string | **sim** |  |

**Respostas:**
- `200` Informações extras — campos: `id`, `Paciente`, `Convenio`, `servicoConvenio`, `produtosConvenio`, `taxasConvenio`, `Autorizacao`, `caraterAtendimento`, `dataAtendimento`

### `GET /faturamento/guias/valores-atualizados/{guiaMae}/{guiaFilha}`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-valores-atualizados-guiamae-guiafilha](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-valores-atualizados-guiamae-guiafilha)
- **Resumo:** Valores atualizados da guia
- **Descrição:** `valorTotal` é só o valor resolvido do serviço, apesar do nome — não é a soma de produtos+taxas.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaMae` | path | string | **sim** |  |
| `guiaFilha` | path | string | **sim** |  |

**Respostas:**
- `200` Valores atualizados (em reais) — campos: `servico`, `produtos`, `taxas`, `valorTotal`, `operadora`

### `GET /faturamento/guias/conversoes-convenio/{guiaMae}/{guiaFilha}/{convenioId}`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-conversoes-convenio-guiamae-guiafilha-convenioid](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-conversoes-convenio-guiamae-guiafilha-convenioid)
- **Resumo:** Conversões de convênio disponíveis para a guia

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaMae` | path | string | **sim** |  |
| `guiaFilha` | path | string | **sim** |  |
| `convenioId` | path | integer | **sim** |  |

**Respostas:**
- `200` Conversões disponíveis (em reais) — campos: `servicoConvenio`, `produtosConvenio`, `taxasConvenio`

### `GET /faturamento/guias/{guiaMae}/filhas`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-guiamae-filhas](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-guiamae-filhas)
- **Resumo:** Listar guias filhas de uma guia mãe
- **Descrição:** A guia mãe (guiaFilha === guiaMae) vem primeiro na lista.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaMae` | path | string | **sim** |  |

**Respostas:**
- `200` Lista de guias filhas — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `atendimentoId`, `servicoAtendimentoId`, `dataAtendimento`, `status`, `guiaMae`, `guiaFilha`, `valor`

### `GET /faturamento/guias/servico/{guiaFilha}`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-servico-guiafilha](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-servico-guiafilha)
- **Resumo:** Serviço vinculado a uma guia filha
- **Descrição:** **Payload grande**: devolve as linhas cruas de `ServicoAtendimento` (toda coluna do modelo) com relações completas de colaborador, conversão de convênio, produtos/taxas/equipamentos usados — não um resumo. Valores (`valorServico`, `valorServicoConvertido`) vêm em centavos, sem conversão.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaFilha` | path | string | **sim** |  |

**Respostas:**
- `200` Linhas de ServicoAtendimento (payload grande, ver descrição) — lista crua

### `GET /faturamento/guias/valores-atendimento/{atendimentoId}`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-guias-valores-atendimento-atendimentoid](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-guias-valores-atendimento-atendimentoid)
- **Resumo:** Valores faturados de um atendimento
- **Descrição:** Um item por serviço prestado no atendimento.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `atendimentoId` | path | integer | **sim** |  |

**Respostas:**
- `200` Valores do atendimento (em reais) — lista crua: `servicoAtendimentoId`, `servico`, `produtos`, `taxas`, `totalServico`, `totalProdutos`, `totalTaxas`, `total`

### `PUT /faturamento/guias/{servicoAtendimentoId}`

- **Permissão:** `faturamento:update` · **Manual:** [op-put-faturamento-guias-servicoatendimentoid](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-put-faturamento-guias-servicoatendimentoid)
- **Resumo:** Editar a guia por completo
- **Descrição:** Edição da guia: número da guia, conversão de convênio/colaborador, valores de produto/taxa/serviço. Não sensibiliza estoque (já foi baixado no consumo real do atendimento). **Atualização parcial**: campo omitido mantém o valor atual; `null` limpa; lista omitida mantém; lista enviada substitui (`[]` apaga). - `colaborador`, `colaboradorConvertido`, `servicoConvertido`, `produtos` e `taxas` são opcionais. - `centroConsumoId`, especialidade do executante (`colaborador.colaboradorEspecialidadeId`) e colaborador convertido omitidos mantêm; `null` desvincula. - Produto/taxa com `produtoAtendimentoId`/`taxaAtendimentoId`: só os campos enviados mudam (quantidade, valor, código etc. omitidos mantêm). Produto/taxa sem esse id é adicionado. Itens que não vieram **não** são removidos.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `servicoAtendimentoId` | path | integer | **sim** |  |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** |  |
| `preFaturamento` | objeto | **sim** | Campos da guia a atualizar |

**Respostas:**
- `201` Corpo simples — não ecoa o objeto `preFaturamento` enviado. — campos: `success`, `message`, `numeroGuiaMae`
- `400` responsavelId ausente/inválido

### `PUT /faturamento/guias/{guiaMae}/confirmar`

- **Permissão:** `faturamento:update` · **Manual:** [op-put-faturamento-guias-guiamae-confirmar](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-put-faturamento-guias-guiamae-confirmar)
- **Resumo:** Confirmar pré-faturamento da guia
- **Descrição:** Valida campos TISS obrigatórios (ex.: número da guia da operadora) e marca a guia como pré-faturada.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaMae` | path | string | **sim** |  |

**Respostas:**
- `201` **Corpo de sucesso é o número cru `200`** (não um objeto) — comportamento observado, o use case retorna o literal 200 e o controller devolve isso como corpo com status HTTP 201. — integer
- `400` Guia/serviço não encontrado, ou validação TISS falhou (lista de campos faltando na mensagem)

### `GET /faturamento/divergencias`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-divergencias](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-divergencias)
- **Resumo:** Listar divergências atendido x faturado
- **Descrição:** Cache Redis de 60s (quando disponível) — dado pode estar até 60s desatualizado.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `page` | query | integer | não | mín. 1; padrão `1` |
| `pageSize` | query | integer | não | mín. 1; máx. 200; padrão `20` |

**Respostas:**
- `200` Lista paginada. — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `numeroGuiaMae`, `autorizacaoId`, `atendimentoId`, `pacienteNome`, `convenioNome`, `detectadoEm`, `motivoDivergencia`

### `POST /faturamento/divergencias/{numeroGuiaMae}/faturar-diferenca`

- **Permissão:** `faturamento:update` · **Manual:** [op-post-faturamento-divergencias-numeroguiamae-faturar-diferenca](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-post-faturamento-divergencias-numeroguiamae-faturar-diferenca)
- **Resumo:** Faturar a diferença de uma divergência
- **Descrição:** Para itens sub-faturados, inclui a diferença num lote. Bloqueado (409) se houver item sobre-faturado — esse caso exige correção manual.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `numeroGuiaMae` | path | string | **sim** |  |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** |  |

**Respostas:**
- `200` Diferença faturada — campos: `numeroGuiaMae`, `loteId`, `servicoAtendimentoIdsFaturados`
- `400` responsavelId ausente/inválido, ou não há divergência pendente para esta guia
- `409` Item sobre-faturado, ou a diferença não corresponde a nenhum registro — exige correção manual

### `GET /faturamento/recebimento`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-recebimento](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-recebimento)
- **Resumo:** Listar recebimento físico de guias

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `page` | query | integer | não |  |
| `pageSize` | query | integer | não |  |
| `numeroGuia` | query | string | não |  |

**Respostas:**
- `200` Lista paginada — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `id`, `numeroGuia`, `statusRecebimento`, `registradoEm`, `colaborador`, `paciente`, `convenio`

### `GET /faturamento/recebimento/opcoes`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-recebimento-opcoes](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-recebimento-opcoes)
- **Resumo:** Opções de filtro do recebimento de guia

**Respostas:**
- `200` Opções (valores distintos já cadastrados) — campos: `colaboradores`, `convenios`, `servicos`, `statusGuia`, `numeroGuias`, `pacientes`

### `GET /faturamento/recebimento/{id}/eventos`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-recebimento-id-eventos](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-recebimento-id-eventos)
- **Resumo:** Histórico de uma guia no recebimento (#723)
- **Descrição:** Cada recebimento e devolução da linha, do mais antigo ao mais novo. `origem`: TELA, API ou MIGRACAO (registro que existia antes do histórico).

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id da linha do recebimento (campo `id` da listagem) |

**Respostas:**
- `200` Eventos — lista crua: `id`, `statusRecebimento`, `colaborador`, `origem`, `motivo`, `data`

### `POST /faturamento/recebimento/registrar`

- **Permissão:** `faturamento:create` · **Manual:** [op-post-faturamento-recebimento-registrar](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-post-faturamento-recebimento-registrar)
- **Resumo:** Registrar recebimento físico de guias
- **Descrição:** Regras (#723): a guia precisa existir (`servicoAtendimentoId`) e o `codigoLido` tem de ser o nº da guia ou da guia mãe; guia anulada, com atendimento cancelado ou não concluído é recusada; guia já recebida não é gravada de novo (`JA_RECEBIDA`); guia devolvida só é recebida de novo com `confirmarRecebimentoDevolvida: true` (senão `PEDE_CONFIRMACAO`). Cada gravação vira um evento no histórico (origem API). Registro por nº da guia + convênio.

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** |  |
| `guias` | lista de objeto | **sim** | máx. itens 500 |
| `guias[].codigoLido` | string | **sim** |  |
| `guias[].servicoAtendimentoId` | integer | **sim** |  |
| `guias[].confirmarRecebimentoDevolvida` | boolean | não |  |

**Respostas:**
- `200` Nada gravado, só avisos (já recebida, pede confirmação). — campos: `message`, `gravadas`, `recusadas`, `jaRecebidas`, `pedemConfirmacao`, `resultados`; item de `resultados`: `codigoLido`, `servicoAtendimentoId`, `situacao`, `gravada`, `mensagem`
- `201` Ao menos uma guia gravada. `resultados` traz cada guia. — campos: `message`, `gravadas`, `recusadas`, `jaRecebidas`, `pedemConfirmacao`, `resultados`; item de `resultados`: `codigoLido`, `servicoAtendimentoId`, `situacao`, `gravada`, `mensagem`
- `400` Nenhuma guia informada, mais de 500, ou responsavelId ausente/inválido
- `422` Todas as guias recusadas.

### `POST /faturamento/recebimento/devolver`

- **Permissão:** `faturamento:update` · **Manual:** [op-post-faturamento-recebimento-devolver](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-post-faturamento-recebimento-devolver)
- **Resumo:** Registrar devolução de guias
- **Descrição:** Regras (#723): motivo obrigatório (`motivo` geral ou por guia); só devolve guia registrada como recebida; guia em lote, faturada, com XML gerado, enviada ou com conta a receber não pode ser devolvida. Cada devolução vira um evento no histórico, com o motivo.

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** |  |
| `motivo` | string | não |  |
| `guias` | lista de objeto | **sim** | máx. itens 500 |
| `guias[].codigoLido` | string | **sim** |  |
| `guias[].servicoAtendimentoId` | integer | **sim** |  |
| `guias[].motivo` | string | não |  |

**Respostas:**
- `200` Ao menos uma guia devolvida, ou só avisos. `resultados` traz cada guia. — campos: `message`, `gravadas`, `recusadas`, `jaRecebidas`, `pedemConfirmacao`, `resultados`; item de `resultados`: `codigoLido`, `servicoAtendimentoId`, `situacao`, `gravada`, `mensagem`
- `400` Nenhuma guia informada, mais de 500, ou responsavelId ausente/inválido
- `422` Todas as guias recusadas.

### `GET /faturamento/glosas`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-glosas](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-glosas)
- **Resumo:** Listar itens em conta a receber (elegíveis a glosa)

**Respostas:**
- `200` Lista de itens — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `numeroLote`, `valorTotal`, `status`, `convenio`, `dataAtendimento`, `guiaMae`

### `POST /faturamento/glosas`

- **Permissão:** `glosa:update` · **Manual:** [op-post-faturamento-glosas](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-post-faturamento-glosas)
- **Resumo:** Gravar a decisão da glosa por item (aceitar, recorrer, negar) — uma cobrança ou lote
- **Descrição:** Valores em **reais**. Mesmas regras da tela Faturamento › Glosas. **Aceito (3)** encerra o saldo em aberto da cobrança como *glosa aceita*: a parcela fica paga com valor pago 0, desconto = glosa, sem conta caixa nem forma de pagamento — não é recebimento e não entra em caixa. Parte aceita e parte em recurso: a parcela é desdobrada e o resto segue em aberto. **Em recurso (2)** e **Negado (4)** só gravam o item. Transições: Não tratado → qualquer; Em recurso → Aceito ou Negado; Aceito e Negado são finais. Cobrança com parcela já paga: a parcela paga nunca muda; a soma de `valorPago` dos itens tem que bater com o que as parcelas já receberam, e a glosa aceita não pode passar do saldo em aberto (409 com os valores). Cobrança sem atendimento ligado é aceita (grava pelo item; Em recurso fica só no item). **Idempotente:** reenviar o mesmo conteúdo responde `SEM_ALTERACAO` sem gravar. **Lote:** envie `{ cobrancas: [...] }` (até 200) — uma transação por cobrança, resposta **207** com o resultado de cada uma. Cada gravação fica no log de auditoria (antes/depois, autor API_EXTERNA).

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `(opção 1)` | objeto | não |  |
| `movimentacaoFinanceiraId` | integer | não | Id da cobrança (movimentação financeira) |
| `version` | integer | não | Versão lida (opcional). Diferente da gravada = 409. |
| `itens` | lista de objeto | não |  |
| `itens[].registroFinanceiroId` | integer | não | Id do item da cobrança (RegistroFinanceiro) |
| `itens[].statusGlosaId` | integer | não | valores: `1`, `2`, `3`, `4`; 1 Não tratado, 2 Em recurso, 3 Aceito, 4 Negado (GET /faturamento/glosas/decisao/status) |
| `itens[].motivoGlosaId` | integer | não | Tabela 38 TISS (GET /faturamento/glosas/decisao/motivos). Obrigatório fora de Não tratado. |
| `itens[].valorPago` | number | não | Reais: quanto o convênio pagou do item |
| `itens[].valorGlosado` | number | não | Reais (opcional). Se vier, tem que ser o faturado do item menos valorPago. |
| `itens[].justificativa` | string | não |  |
| `(opção 2)` | objeto | não |  |
| `cobrancas` | lista de objeto | não | máx. itens 200 |
| `cobrancas[].movimentacaoFinanceiraId` | integer | não | Id da cobrança (movimentação financeira) |
| `cobrancas[].version` | integer | não | Versão lida (opcional). Diferente da gravada = 409. |
| `cobrancas[].itens` | lista de objeto | não |  |
| `cobrancas[].itens[].registroFinanceiroId` | integer | não | Id do item da cobrança (RegistroFinanceiro) |
| `cobrancas[].itens[].statusGlosaId` | integer | não | valores: `1`, `2`, `3`, `4`; 1 Não tratado, 2 Em recurso, 3 Aceito, 4 Negado (GET /faturamento/glosas/decisao/status) |
| `cobrancas[].itens[].motivoGlosaId` | integer | não | Tabela 38 TISS (GET /faturamento/glosas/decisao/motivos). Obrigatório fora de Não tratado. |
| `cobrancas[].itens[].valorPago` | number | não | Reais: quanto o convênio pagou do item |
| `cobrancas[].itens[].valorGlosado` | number | não | Reais (opcional). Se vier, tem que ser o faturado do item menos valorPago. |
| `cobrancas[].itens[].justificativa` | string | não |  |

**Respostas:**
- `200` Uma cobrança: GRAVADO ou SEM_ALTERACAO — campos: `movimentacaoFinanceiraId`, `status`, `http`, `mensagem`
- `207` Lote: resultado de cada cobrança — campos: `resultados`; item de `resultados`: `movimentacaoFinanceiraId`, `status`, `http`, `mensagem`
- `400` Item fora da cobrança, valor pago maior que o faturado, motivo ausente/inexistente
- `409` Transição não permitida, versão desatualizada, pago dos itens não bate com as parcelas ou glosa aceita maior que o aberto

### `POST /faturamento/glosas/itens`

- **Permissão:** `glosa:update` · **Manual:** [op-post-faturamento-glosas-itens](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-post-faturamento-glosas-itens)
- **Resumo:** Glosar itens de uma cobrança (lançar a glosa, Não tratado) — uma cobrança ou lote
- **Descrição:** Valores em **reais**. Mesmo efeito do botão *Glosar* do Registro Financeiro: grava no item o valor glosado, o motivo (Tabela 38 TISS) e a observação, com status **Não tratado**. **Não mexe em parcela** — o saldo só é encerrado quando a glosa é aceita (`POST /faturamento/glosas` com `statusGlosaId` 3). Vale com a cobrança já paga. `valorGlosado` é o **total** glosado do item (não o acréscimo): igual ao gravado responde `SEM_ALTERACAO`; maior lança só a diferença; menor responde 409. Por isso o lote pode ser reenviado sem dobrar. Item com glosa já tratada (Em recurso, Aceito, Negado) não recebe glosa nova por aqui (409). Soma da glosa acima do faturado do item: 400. **Lote:** `{ cobrancas: [...] }` (até 200) — uma transação por cobrança, resposta **207**.

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `(opção 1)` | objeto | não |  |
| `movimentacaoFinanceiraId` | integer | não |  |
| `itens` | lista de objeto | não |  |
| `itens[].registroFinanceiroId` | integer | não |  |
| `itens[].valorGlosado` | number | não | Reais: total glosado do item |
| `itens[].motivoGlosaId` | integer | não | GET /faturamento/glosas/decisao/motivos |
| `itens[].observacao` | string | não |  |
| `(opção 2)` | objeto | não |  |
| `cobrancas` | lista de objeto | não | máx. itens 200 |

**Respostas:**
- `200` Uma cobrança: GRAVADO ou SEM_ALTERACAO — campos: `movimentacaoFinanceiraId`, `status`, `mensagem`
- `207` Lote: resultado de cada cobrança (GRAVADO, SEM_ALTERACAO ou ERRO com http e mensagem)
- `400` Item fora da cobrança, item repetido, glosa acima do faturado ou motivo inexistente
- `409` valorGlosado menor que o já glosado, ou glosa do item já tratada

### `GET /faturamento/glosas/decisao/status`

- **Permissão:** `glosa:read` · **Manual:** [op-get-faturamento-glosas-decisao-status](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-glosas-decisao-status)
- **Resumo:** Status da decisão de glosa
- **Descrição:** 1 Não tratado, 2 Em recurso, 3 Aceito, 4 Negado.

**Respostas:**
- `200` Lista — lista crua: `id`, `descricao`

### `GET /faturamento/glosas/decisao/motivos`

- **Permissão:** `glosa:read` · **Manual:** [op-get-faturamento-glosas-decisao-motivos](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-glosas-decisao-motivos)
- **Resumo:** Motivos de glosa (Tabela 38 TISS)
- **Descrição:** Id usado em `motivoGlosaId` no POST /faturamento/glosas.

**Respostas:**
- `200` Lista — lista crua: `id`, `codigo`, `nome`

### `GET /faturamento/glosas/guia/{guiaMae}`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-glosas-guia-guiamae](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-glosas-guia-guiamae)
- **Resumo:** Listar serviços/produtos/taxas de uma guia mãe
- **Descrição:** Não é uma lista apesar do nome — é um único objeto agregado com três arrays internos. `valor`/`valorPagoGlosa` aqui vêm como string, em centavos brutos (diferente de `valorTotal` de `/glosas`, que é string em reais).

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `guiaMae` | path | string | **sim** |  |

**Respostas:**
- `200` Itens da guia — campos: `numeroLote`, `status`, `convenio`, `dataAtendimento`, `guiaMae`, `servicos`, `produtos`, `taxa`

### `GET /faturamento/glosas/status`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-glosas-status](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-glosas-status)
- **Resumo:** Listar status de glosa possíveis
- **Descrição:** `id` não é numérico — é o próprio valor do enum como texto (ex.: `"GLOSADO"`).

**Respostas:**
- `200` Lista de status — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `id`, `descricao`

### `GET /faturamento/glosas/motivos`

- **Permissão:** `faturamento:read` · **Manual:** [op-get-faturamento-glosas-motivos](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-get-faturamento-glosas-motivos)
- **Resumo:** Listar motivos de glosa

**Respostas:**
- `200` Lista de motivos — campos: `dados`, `page`, `pageSize`, `total`, `totalPages`; item de `dados`: `id`, `nome`

### `PUT /faturamento/glosas/produto`

- **Permissão:** `faturamento:update` · **Manual:** [op-put-faturamento-glosas-produto](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-put-faturamento-glosas-produto)
- **Resumo:** Registrar glosa de produto
- **Descrição:** Só grava o resultado da glosa no item (não gera lançamento financeiro). **Nomes de campo reais do body (confirmados no código, diferentes do que o nome sugere):** `ProdutoAtendimentoId` — apesar do nome, é o id de `produtoConvercao` (a linha de conversão pelo convênio), não o id de `ProdutoAtendimento`. `valorPagoGlosa` precisa ser enviado em **centavos** (padrão diferente de outras rotas de faturamento, que usam reais). Erro de `motivoGlosado` (id) não encontrado em `term_mensagens` devolve **401**, não 400/422 — comportamento observado, não é sobre autenticação.

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `ProdutoAtendimentoId` | integer | não | Id de produtoConvercao, apesar do nome |
| `motivoGlosado` | integer | não | Id em term_mensagens |
| `statusGlosado` | string | não |  |
| `valorPagoGlosa` | integer | não | Centavos, não reais |

**Respostas:**
- `200` Nenhum eco do registro atualizado. — campos: `message`, `success`

### `PUT /faturamento/glosas/taxa`

- **Permissão:** `faturamento:update` · **Manual:** [op-put-faturamento-glosas-taxa](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-put-faturamento-glosas-taxa)
- **Resumo:** Registrar glosa de taxa
- **Descrição:** Mesmas ressalvas de `PUT /faturamento/glosas/produto` (id é de `taxaConvercao`, `valorPagoGlosa` em centavos, erro de motivo devolve 401).

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `TaxaDocumentoId` | integer | não | Id de taxaConvercao, apesar do nome |
| `motivoGlosado` | integer | não |  |
| `statusGlosado` | string | não |  |
| `valorPagoGlosa` | integer | não | Centavos, não reais |

**Respostas:**
- `200` Nenhum eco do registro atualizado. — campos: `message`, `success`

### `PUT /faturamento/glosas/servico`

- **Permissão:** `faturamento:update` · **Manual:** [op-put-faturamento-glosas-servico](https://www.rabisistemas.com.br/manual/api-externa/referencia-operacao.html#op-put-faturamento-glosas-servico)
- **Resumo:** Registrar glosa de serviço
- **Descrição:** Mesmas ressalvas de `PUT /faturamento/glosas/produto` (id é de `servicoConversao`, `valorPagoGlosa` em centavos, erro de motivo devolve 401).

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `ServicoAtendimentoId` | integer | não | Id de servicoConversao, apesar do nome |
| `motivoGlosado` | integer | não |  |
| `statusGlosado` | string | não |  |
| `valorPagoGlosa` | integer | não | Centavos, não reais |

**Respostas:**
- `200` Nenhum eco do registro atualizado. — campos: `message`, `success`
