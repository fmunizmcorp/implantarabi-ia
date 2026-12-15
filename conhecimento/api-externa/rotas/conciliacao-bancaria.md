# Rotas — Conciliação bancária (11 operações)

> **Fonte:** Swagger oficial https://api.rabisistemas.com.br/external-docs/ (snapshot `spec/openapi-2026-12-15.json`) · **Conferido em:** 2026-12-15
> **Vale para:** produção (Swagger publicado em 2026-12-15) · **Kit:** v0.4.1

> Arquivo **gerado** por `ferramentas/rabi_api/gerar_rotas.py` — não edite à mão; rode `python3 ferramentas/rabi_api/atualizar_spec.py` para atualizar. Toda rota pode responder também `401` (chave rejeitada), `403` (chave sem a permissão) e `503` (falha ao validar a chave) — ver [convenções](../convencoes.md) e [chave e token](../chave-e-token.md).

## Operações

- `POST /financeiro/conciliacao-bancaria/extratos`
- `GET /financeiro/conciliacao-bancaria/lancamentos`
- `GET /financeiro/conciliacao-bancaria/dois-lados`
- `GET /financeiro/conciliacao-bancaria/pendencias`
- `GET /financeiro/conciliacao-bancaria/lancamentos/{id}/candidatos`
- `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/conciliar`
- `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/vincular`
- `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/criar-lancamento`
- `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/desfazer`
- `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/ignorar`
- `POST /financeiro/conciliacao-bancaria/parcelas/{id}/conta-caixa`

### `POST /financeiro/conciliacao-bancaria/extratos`

- **Permissão:** `financeiro:create` · **Manual:** [op-post-financeiro-conciliacao-bancaria-extratos](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-extratos)
- **Resumo:** 1. Importar extrato OFX (e conciliar automaticamente o que é óbvio)
- **Descrição:** **Fluxo da conciliação:** 1) importe o OFX aqui → 2) veja o que ficou pendente em `GET /lancamentos` (cada um já vem com até 3 `sugestoes`) ou em `GET /dois-lados` → 3) concilie com `POST /lancamentos/{id}/conciliar`, crie o lançamento que falta com `criar-lancamento` ou ignore. O OFX vai no JSON: `ofxBase64` (bytes do arquivo em base64, **preferível** — preserva a codificação) **ou** `ofx` (texto), um dos dois, até 5 MB. Não escolhe conta caixa: cada lançamento casa com o pagamento de qualquer conta. Reimportar o mesmo extrato (ou um período que se sobrepõe) não duplica: o que já existe volta em `duplicados`. Logo depois de importar, cada lançamento que tem **um único** pagamento claramente igual (mesmo valor e sentido, dia próximo, nome/CPF) é conciliado sozinho (`autoConciliados`, marcados com `conciliacaoAutomatica: true`); o resto fica PENDENTE com sugestões. Quem age é o colaborador de `responsavelId`: sem permissão de conciliar no financeiro, importa mas não concilia nada sozinho.

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |
| `ofxBase64` | string | não | Arquivo .ofx inteiro em base64. |
| `ofx` | string | não | Conteúdo do OFX em texto (alternativa a ofxBase64). |
| `nomeArquivo` | string | não | Só para identificar a importação. Padrão: extrato-api.ofx |

**Respostas:**
- `201` Extrato importado — campos: `importacaoId`, `novos`, `duplicados`, `periodoInicio`, `periodoFim`, `autoConciliados`
- `400` OFX ausente/duplicado (ofx e ofxBase64 juntos), inválido, sem lançamentos ou acima de 5 MB; responsavelId ausente ou inativo

### `GET /financeiro/conciliacao-bancaria/lancamentos`

- **Permissão:** `financeiro:read` · **Manual:** [op-get-financeiro-conciliacao-bancaria-lancamentos](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-get-financeiro-conciliacao-bancaria-lancamentos)
- **Resumo:** 2. Listar lançamentos do extrato (pendentes já com sugestões)
- **Descrição:** Até 500 lançamentos, do mais novo para o mais antigo. Cada lançamento **PENDENTE** vem com `sugestoes` (até 3 pagamentos prováveis, com `score` 0–100 e o `motivo`) e `idadeDias`. Créditos de cartão também sugerem a venda bruta (o banco credita o líquido, até 35 dias depois), e créditos de convênio sugerem o título do lote em aberto (`baixaConvenio`). Valores em **centavos**.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `responsavelId` | query | integer | **sim** | Colaborador (já cadastrado e ativo) que está consultando. Obrigatório: toda consulta ao extrato fica no log de acesso (LGPD) em nome dele. |
| `status` | query | string | não | valores: `PENDENTE`, `CONCILIADO`, `IGNORADO`; Sem ele, todos. |
| `contaCaixaId` | query | integer | não | Filtra pela conta caixa (ver GET /financeiro/contas-caixa). Sem ele, todas as contas. |
| `inicio` | query | string (date) | não | Data inicial (AAAA-MM-DD), pela data do lançamento no banco. |
| `fim` | query | string (date) | não | Data final (AAAA-MM-DD), inclusiva. |

**Respostas:**
- `200` Lançamentos — lista crua: `id`, `version`, `importacaoId`, `contaCaixaId`, `data`, `valor`, `sentido`, `descricao`, `idExterno`, `status`, `conciliacaoAutomatica`, `conciliadoEm`, `conciliadoPor`, `motivoIgnorado`, `baixouDuplicata`, `movimentacaoGeradaId`, `itensConciliacao`, `idadeDias`, `sugestoes`
- `400` Data fora do formato AAAA-MM-DD ou responsavelId ausente/inativo

### `GET /financeiro/conciliacao-bancaria/dois-lados`

- **Permissão:** `financeiro:read` · **Manual:** [op-get-financeiro-conciliacao-bancaria-dois-lados](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-get-financeiro-conciliacao-bancaria-dois-lados)
- **Resumo:** Os dois lados: pagamentos sem par no banco × extrato sem par (e o que já bateu)
- **Descrição:** É a visão principal da tela: no período, de um lado os **pagamentos** do sistema (parcelas pagas, de todas as contas) que ainda não têm par no banco; do outro, os **lançamentos do banco** sem par no sistema — cada um já com o pagamento sem par mais provável em `sugestao`. `pares` traz o que já foi conciliado (os automáticos primeiro, para conferir). Sem `inicio`, começa na pendência mais antiga (mínimo 30 dias, máximo 1 ano antes do `fim`). Sem `fim`, hoje. Valores em **centavos**.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `responsavelId` | query | integer | **sim** | Colaborador (já cadastrado e ativo) que está consultando. Obrigatório: toda consulta ao extrato fica no log de acesso (LGPD) em nome dele. |
| `contaCaixaId` | query | integer | não | Filtra pela conta caixa (ver GET /financeiro/contas-caixa). Sem ele, todas as contas. |
| `inicio` | query | string (date) | não | Data inicial (AAAA-MM-DD), pela data do lançamento no banco. |
| `fim` | query | string (date) | não | Data final (AAAA-MM-DD), inclusiva. |

**Respostas:**
- `200` Os dois lados do período — campos: `inicio`, `fim`, `sistema`, `banco`, `pares`, `totais`
- `400` Data fora do formato ou responsavelId ausente/inativo

### `GET /financeiro/conciliacao-bancaria/pendencias`

- **Permissão:** `financeiro:read` · **Manual:** [op-get-financeiro-conciliacao-bancaria-pendencias](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-get-financeiro-conciliacao-bancaria-pendencias)
- **Resumo:** Resumo das pendências por idade
- **Descrição:** Uma linha com a contagem de lançamentos PENDENTES por faixa de idade e os créditos que não têm nenhum pagamento parecido no sistema (provável recebimento não lançado). Sem pendência, volta `[]`. Valores em **centavos**.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `responsavelId` | query | integer | **sim** | Colaborador (já cadastrado e ativo) que está consultando. Obrigatório: toda consulta ao extrato fica no log de acesso (LGPD) em nome dele. |
| `contaCaixaId` | query | integer | não | Filtra pela conta caixa (ver GET /financeiro/contas-caixa). Sem ele, todas as contas. |

**Respostas:**
- `200` Resumo — lista crua: `conta_caixa_id`, `conta`, `pendentes`, `valor_creditos`, `valor_debitos`, `ate_3_dias`, `de_4_a_7_dias`, `de_8_a_30_dias`, `mais_de_30_dias`, `mais_antigo`, `creditos_sem_lancamento`

### `GET /financeiro/conciliacao-bancaria/lancamentos/{id}/candidatos`

- **Permissão:** `financeiro:read` · **Manual:** [op-get-financeiro-conciliacao-bancaria-lancamentos-id-candidatos](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-get-financeiro-conciliacao-bancaria-lancamentos-id-candidatos)
- **Resumo:** Procurar pagamentos para casar com o lançamento
- **Descrição:** Quando a sugestão não é a certa: lista até 30 parcelas ainda sem par do mesmo sentido (crédito → recebimentos, inclusive títulos de convênio em aberto; débito → pagamentos). `busca` aceita **nome** (paciente, convênio, fornecedor), **número do lote** ou **valor** em reais (`150,00` ou `150.00`).

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id do lançamento do extrato (`id` em GET /lancamentos ou `lancamentoId` em GET /dois-lados). |
| `responsavelId` | query | integer | **sim** | Colaborador (já cadastrado e ativo) que está consultando. Obrigatório: toda consulta ao extrato fica no log de acesso (LGPD) em nome dele. |
| `busca` | query | string | não | Nome, lote ou valor em reais. |

**Respostas:**
- `200` Candidatos — lista crua: `duplicataId`, `valor`, `dataPagamento`, `vencimento`, `referencia`, `formaPagamento`, `contaCaixa`, `baixaConvenio`
- `404` Lançamento não encontrado

### `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/conciliar`

- **Permissão:** `financeiro:update` · **Manual:** [op-post-financeiro-conciliacao-bancaria-lancamentos-id-conciliar](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-lancamentos-id-conciliar)
- **Resumo:** 3. Conciliar o lançamento com uma ou mais parcelas
- **Descrição:** ; o `responsavelId` precisa ter permissão de **conciliar** no financeiro (senão 403). - Um pagamento: `duplicataId` (ou `duplicataIds: [id]`). - Vários pagamentos num só lançamento (ex.: depósito de vários dinheiros): `duplicataIds`. Todas pagas, do mesmo sentido, e a **soma do valor pago tem que ser igual** ao lançamento. - Título em aberto de convênio (`baixaConvenio` na sugestão): um por vez; conciliar **dá a baixa** com o valor creditado (a diferença fica como glosa). Mande `version` (de GET /lancamentos) para não sobrescrever o que outra pessoa fez ao mesmo tempo (409).

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id do lançamento do extrato (`id` em GET /lancamentos ou `lancamentoId` em GET /dois-lados). |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |
| `duplicataIds` | lista de integer | não | Parcelas (uma ou várias). |
| `duplicataId` | integer | não | Atalho para uma parcela só. |
| `version` | integer | não | Versão do lançamento lida antes. |

**Respostas:**
- `200` Conciliado — campos: `id`, `version`, `status`, `valor`, `sentido`, `data`, `conciliadoPorId`, `conciliadoEm`, `conciliacaoAutomatica`, `baixouDuplicata`
- `400` Soma não bate, sentido diferente, parcela não paga ou corpo inválido
- `404` Lançamento ou parcela não encontrados
- `409` Lançamento já tratado, parcela já conciliada ou alterado por outra pessoa

### `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/vincular`

- **Permissão:** `financeiro:update` · **Manual:** [op-post-financeiro-conciliacao-bancaria-lancamentos-id-vincular](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-lancamentos-id-vincular)
- **Resumo:** Trocar o par (desfaz o vínculo atual e liga às parcelas informadas)
- **Descrição:** Para corrigir uma conciliação (inclusive a automática) que bateu no pagamento errado, num passo só. Mesmas regras de `conciliar`.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id do lançamento do extrato (`id` em GET /lancamentos ou `lancamentoId` em GET /dois-lados). |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |
| `duplicataIds` | lista de integer | **sim** |  |

**Respostas:**
- `200` Vinculado — campos: `id`, `version`, `status`, `valor`, `sentido`, `data`, `conciliadoPorId`, `conciliadoEm`, `conciliacaoAutomatica`, `baixouDuplicata`
- `400` Corpo inválido ou soma não bate
- `404` Lançamento não encontrado

### `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/criar-lancamento`

- **Permissão:** `financeiro:create` · **Manual:** [op-post-financeiro-conciliacao-bancaria-lancamentos-id-criar-lancamento](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-lancamentos-id-criar-lancamento)
- **Resumo:** Criar no financeiro o que só existe no banco (tarifa, rendimento, Pix não lançado) e já conciliar
- **Descrição:** Cria a movimentação com a parcela **paga** na data e no valor do banco e já concilia. Crédito vira recebimento; débito vira pagamento. Para não duplicar o que a recepção já lançou, recusa (409) quando o lançamento tem sugestão forte — confira as sugestões e, se for mesmo outro valor, reenvie com `confirmarMesmoComSugestao: true`.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id do lançamento do extrato (`id` em GET /lancamentos ou `lancamentoId` em GET /dois-lados). |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |
| `categoriaDePagamentoId` | integer | **sim** | Categoria do lançamento (ex.: Tarifas bancárias). |
| `tipoDePagamentoId` | integer | **sim** | Forma de pagamento (ex.: PIX, Débito em conta). |
| `descricao` | string | não |  |
| `centroDeCustoId` | integer | não |  |
| `tipoMovimentacaoFinanceira` | string | não | valores: `EMPRESA`, `FORNECEDOR`, `PACIENTE` |
| `fornecedorId` | integer | não | Com tipoMovimentacaoFinanceira FORNECEDOR. |
| `pacienteId` | integer | não | Com tipoMovimentacaoFinanceira PACIENTE. |
| `contaCaixaId` | integer | não | Conta em que a parcela fica. |
| `confirmarMesmoComSugestao` | boolean | não | padrão `False` |

**Respostas:**
- `201` Movimentação criada e conciliada — campos: `movimentacaoFinanceiraId`, `duplicataId`
- `400` Faltou categoria, forma de pagamento, conta caixa, fornecedor (FORNECEDOR) ou paciente (PACIENTE)
- `404` Lançamento não encontrado
- `409` Lançamento já tratado, ou tem sugestão forte (mande confirmarMesmoComSugestao)

### `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/desfazer`

- **Permissão:** `financeiro:update` · **Manual:** [op-post-financeiro-conciliacao-bancaria-lancamentos-id-desfazer](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-lancamentos-id-desfazer)
- **Resumo:** Desfazer a conciliação (o lançamento volta a PENDENTE)
- **Descrição:** Só quem conciliou/ignorou ou quem tem permissão de **desconciliar** no financeiro (senão 403). Se a conciliação tinha dado baixa num título de convênio, a baixa é desfeita junto.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id do lançamento do extrato (`id` em GET /lancamentos ou `lancamentoId` em GET /dois-lados). |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |

**Respostas:**
- `200` Desfeito — campos: `id`, `version`, `status`, `valor`, `sentido`, `data`, `conciliadoPorId`, `conciliadoEm`, `conciliacaoAutomatica`, `baixouDuplicata`
- `404` Lançamento não encontrado
- `409` O lançamento já está pendente

### `POST /financeiro/conciliacao-bancaria/lancamentos/{id}/ignorar`

- **Permissão:** `financeiro:update` · **Manual:** [op-post-financeiro-conciliacao-bancaria-lancamentos-id-ignorar](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-lancamentos-id-ignorar)
- **Resumo:** Ignorar o lançamento (não precisa de par)
- **Descrição:** Para o que não tem nem vai ter pagamento no sistema (ex.: transferência entre contas da própria clínica). O motivo é obrigatório e fica registrado. Dá para voltar com `desfazer`.

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id do lançamento do extrato (`id` em GET /lancamentos ou `lancamentoId` em GET /dois-lados). |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |
| `motivo` | string | **sim** |  |

**Respostas:**
- `200` Ignorado — campos: `ok`
- `400` Sem motivo (mínimo 3 letras)
- `404` Lançamento não encontrado
- `409` Lançamento já tratado

### `POST /financeiro/conciliacao-bancaria/parcelas/{id}/conta-caixa`

- **Permissão:** `financeiro:update` · **Manual:** [op-post-financeiro-conciliacao-bancaria-parcelas-id-conta-caixa](https://www.rabisistemas.com.br/manual/api-externa/index.html#op-post-financeiro-conciliacao-bancaria-parcelas-id-conta-caixa)
- **Resumo:** Trocar a conta caixa de um pagamento lançado na conta errada
- **Descrição:** Corrige a conta da parcela paga (ex.: Pix lançado no caixa quando caiu no banco). Mande `version` da parcela para não sobrescrever alteração de outra pessoa (409).

| Parâmetro | Onde | Tipo | Obrig. | Observação |
|---|---|---|---|---|
| `id` | path | integer | **sim** | id da parcela (duplicata). |

**Corpo** (`application/json`, obrigatório):

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `responsavelId` | integer | **sim** | Colaborador (já cadastrado e ativo) que está agindo. Valem as permissões DELE no financeiro (conciliar, desfazer) e ele fica registrado como autor. |
| `contaCaixaId` | integer | **sim** | Conta certa (ver GET /financeiro/contas-caixa). |
| `version` | integer | não | Versão da parcela lida antes. |

**Respostas:**
- `200` Conta trocada — campos: `duplicataId`, `contaCaixaId`, `contaAnterior`
- `400` Conta inválida
- `404` Parcela ou conta não encontrada
- `409` Parcela não paga, dinheiro já levado numa transferência, ou alterada por outra pessoa
