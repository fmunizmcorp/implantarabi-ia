# Defeitos conhecidos da API externa — o que foi corrigido, o que resta, como detectar

> **Fonte:** experiência de implantação real (medições de 24/09/2026, tarde e noite, e 25/09/2026 ~12h, só leitura) · Swagger de 25/09/2026 (descrições das rotas, snapshot `spec/openapi-2026-09-25.json`) · https://www.rabisistemas.com.br/manual/api-externa/index.html#novidades · https://www.rabisistemas.com.br/manual/api-externa/erros-e-boas-praticas.html#armadilhas · **Conferido em:** 2026-11-22 (código `deploy_prd` de 29/09 a 22/11 + medição de chave)
> **Vale para:** produção em 22/11/2026 · **Kit:** v0.4.0

Status honesto: **"corrigido (medido)"** = medido em produção depois da correção;
**"corrigido (declarado)"** = o manual/Swagger de 25/09 diz que entrou em produção, mas o
kit ainda não mediu — o cliente continua tolerante ao comportamento antigo.

## 1. Quadro geral

| # | Defeito | Status em 25/09/2026 | Como detectar em execução | O que o kit faz |
|---|---|---|---|---|
| 1 | Chave inválida ou revogada respondia **503** (`"Não foi possível validar a chave de API."`) no lugar de 401 | **corrigido (medido 22/11/2026)**: `rbk_` falsa → 401 "Chave de API inválida ou expirada."; `rbt_` falso → 401 "Token de integração inválido, revogado ou expirado."; sem cabeçalho → 401. 503 ficou só para falha real do validador (`apiKeyTenantResolver`) | 401 | `cliente.py`: 401 → `ChaveInvalida`; 503 → uma nova tentativa e depois "indisponível" (só vira `ChaveInvalida` se a mensagem antiga voltar) |
| 2 | Rotas `PUT`/`PATCH` sem dizer se sobrescrevem ou mantêm | **resolvido (01–02/10, `7d16cd50`/`49362b61`)**: regra parcial explícita em 13 rotas; as que não declaram seguem tratadas como sobrescrita | foto depois + diff | [convencoes.md](convencoes.md) §4; `corpo_escrita.py` modo parcial |
| 3 | Swagger se contradizia sobre criar login | corrigido (medido 24/09 noite): existe `POST /colaboradores/{id}/usuario` | `409` = o login já é de **outro** colaborador (desde 27/11 um login existente sem dono é vinculado) | criar login só com lista aprovada |
| 4 | 4 listagens fora do envelope `dados` (`/tabelas-preco` lista crua; `/orcamentos` `{message,data}`; `/financeiro/movimentacoes` `{data,meta}`; `/estoque/saldo-produtos` `{items…}`) | **corrigido (medido 25/09 ~12h)**: as quatro — e também `/grades-colaborador` — devolvem o envelope padrão `{dados, page, pageSize, total, totalPages}` | `normalizar_envelope()` informa o formato lido em `ultima_leitura["formato"]` | o cliente segue aceitando os 5 formatos (reversão ou ambiente antigo) |
| 5 | Rotas sem paginação real (`/estoque` devolvia 7,9 MB; grades e agenda devolviam tudo) | `/estoque`: corrigido (medido 24/09). Grades e `/agendamentos`: corrigido (declarado 25/09 — agenda exige `data`) | `pageSize` da resposta maior que o pedido | ler com filtros; `ler_tudo()` confere total |
| 6 | `GET /faturamento/divergencias` respondia 500 | corrigido (medido 24/09) | — | — |
| 7 | `GET /atendimentos/historico` exigia `pacienteId` sem declarar (erro genérico) | corrigido (medido 24/09): declarado; erro `"Informe pacienteId."` | 400 | sempre mandar `pacienteId` |
| 8 | Faltava `equipamento:read` na chave | corrigido (medido 24/09) | 403 em `/equipamentos` | `testar_chave.py` mostra |
| 9 | Operações sem schema de resposta | melhorou: 155 schemas no Swagger de 25/09 (eram 91 operações sem schema em 24/09) | — | ler a descrição da rota |
| 10 | "Valores sempre em reais" tinha exceções | corrigido no texto (25/09): "reais na maioria"; exceções ditas por rota | somas 100× maiores | tabela de centavos em [convencoes.md](convencoes.md) §3 |
| 11 | Validade da chave só se descobria no 401 | corrigido (declarado 25/09): cabeçalho `X-ApiKey-Expires-At` | cabeçalho ausente = chave antiga/servidor antigo | `cliente.validade`, alerta < 15 dias |
| 13 | **Swagger incompleto no Farol** (`/convenios/{id}/farol/itens\|servicos\|produtos`): a resposta real traz muito mais campos (`conta_no_total`, `motivo_exclusao`, `receita_item_total`, `quantidade_efetiva`, totais do serviço raiz; `receita_sem_zerar`, `origem_receita`, `fonte_id/fonte_nome`, `fator_k`, `custo_status`, `dbg_*`) e, em `/farol/itens`, **não** traz `custo`, `receita`, `farol`, `utiliza` que o Swagger promete | **corrigido no Swagger de 28/09** (campos reais descritos; rota nova `/farol/itens/{servicoRaizId}`) | campo do Swagger ausente na resposta | `conferir_farol.py` usa os nomes reais e aceita os do Swagger; lista completa em [08-farol.md §3](../precos-e-conversao/08-farol.md#3-aba-farol-do-convênio-e-api) |
| 14 | **Swagger incompleto em `GET /convenios/{id}`**: a resposta real traz também datas (`dataFim`, `dataReajuste`, `dataRenovacao`), prazos (`prazo*`), `exigirToken`, `faturadoPagamento`, `limiteParcelasConvenios`, `markup`, ids de kits/XML/perfil fiscal, contato — — em 25/09 **não** trazia `unidadesIds` nem `politicasPorTipoProduto` | **corrigido (medido 28/09)**: o GET traz `unidadesIds` e `politicasPorTipoProduto` (confira contra a régua) | — | base do PUT = GET real + régua + dicionário de IDs ([convencoes.md](convencoes.md) §4.2) |
| 15 | **`GET /servicos/{id}` incompleto** (sem produtos, taxas, equipamentos) | **corrigido (13/10, `7d16cd50` + Swagger 22/11)**: traz `documentos`, `produtoIds` (valor em reais), `equipamentoIds`, `servicoTaxa`, `especialidadesId`, `servicosRelacionados`, `perfilFiscalId` com os nomes do PUT; `GET /colaboradores/{id}` traz `perguntasIds`, `vinculoRepasse`, `mensagem` | campo ausente na leitura | `corpo_escrita.py` lê tudo do GET; `complementos` só para mudar |
| 16 | `POST/PUT /servicos` sem `especialidadesId` (e demais listas) → **500** `Cannot read properties of undefined (reading 'filter')` | **corrigido (código, 28/09 17:43 BRT — commit `4a79cab7` (antes citado como `c73e84de`; a história do `deploy_prd` foi reescrita))** | 500 com essa mensagem | [FAQ F001](../faq-ias/F001-servicos-500-filter.md) |
| 17 | Numa clínica, `GET /servicos/{id}` e `POST /servicos` com **400** "Erro ao processar a operação" desde a atualização de 28/09 14:08 (colunas novas em `servico`), enquanto em outra clínica respondem 200 | **resolvido (declarado 28/09)**: o suporte do Rabi corrigiu o ambiente da clínica; sem mudança de código | leitura que funcionava passa a dar 400 genérico | parar e acionar o suporte — [FAQ F002](../faq-ias/F002-400-generico-area-inteira.md) |
| 18 | Correção geral de 28/09 17:43 (commit `4a79cab7`, antes citado como `c73e84de`): campos omitidos não derrubam mais as rotas; gravações que saíam erradas sem aviso (lotes de pacientes/colaboradores/preços, PUT financeiro/fornecedor, UF, estoque sem lote, contatos, glosa sem motivo) | **corrigido** | — | conferir uma vez o que foi gravado antes: [FAQ F006](../faq-ias/F006-conferir-gravacoes-anteriores-a-28-09.md); resumo em [convencoes.md §7b](convencoes.md) |
| 12 | `/farol/itens` sem filtro de serviço ativo (listava serviços desativados: contagens infladas) | corrigido (declarado 25/09): filtro `servicoAtivo` | total de raízes muito maior que os serviços ativos | usar `apenasAtivosNoConvenio=true&servicoAtivo=true`; cruzar com `GET /servicos?ativo=true` |
| 19 | Produto da composição de serviço enviado sem `valorUnitario` gravava **0** (aviso de implantação real, 02/10) | **corrigido (02/10, `f8c7f474`)**: omitido mantém o valor; produto novo sem valor segue 0; centavos arredondados | valor do produto na composição vai a 0 | enviar `valorUnitario` sempre que for produto novo |
| 20 | Faltava permissão no token = gerar outro token | **corrigido (02/10, `75901fc1`)**: permissões do `rbt_` editáveis sem trocar o valor; 403 traz `escopoFaltante` | 403 | FAQ F008 |
| 21 | Inativar produto/taxa em uso deixava serviço com item morto (#626) | **corrigido (02/10, `7c957a57`)**: 409 `ITEM_EM_USO_EM_SERVICOS` com a lista | 409 | FAQ F007 |
| 22 | Mensagem de 500 técnica (SQL/stack) | **mudou (10/10, `5d151874`)**: "Ocorreu um erro inesperado… (código xxx)" | 500 genérico | FAQ casa por rota + status; guardar o código |
| 23 | Swagger de 22/11 em `PUT /empresas/{id}` diz "Substitui o cadastro por completo (mesmo comportamento do `PUT /convenios/{id}`)" — mas o de convênio é parcial desde 01–02/10 | **corrigido no Swagger de 01/12/2026**: "Substitui o cadastro por completo … (diferente do `PUT /convenios/{id}`, que é parcial)" | — | empresa = **objeto completo**; convênio = parcial (convencoes.md §4) |

## 2. Defeitos que o Swagger **declara em aberto** (conferido no código em 15/12: desconto/alçada de colaborador e atualizar-validacoes seguem abertos; motivo-cancelamento corrigido; demais sem evidência de correção) ("reportado ao time")

| Rota | Defeito | Como detectar | Contorno |
|---|---|---|---|
| `POST /parametros/desconto/colaborador/{id}` | por chave **sempre 401** (código fixa `isAdmin=false`), mesmo com a permissão. `nivel` vai na **query**, não no corpo | 401 nesta rota | pela **tela**. O cliente não confunde com chave inválida |
| `POST /parametros/alcada-compra/colaborador/{id}` | mesmo defeito: sempre 401 | idem | pela tela |
| `POST /parametros/acolhimento/atualizar-validacoes/{pacienteId}` | sempre 401 (a chave não carrega colaborador) | idem | pela tela |
| `PUT /faturamento/glosas/produto` · `/taxa` · `/servico` | `motivoGlosado` inexistente devolve **401** (parece chave) — **reconferir**: em 28/09 o Rabi parou de transformar em 401 erros cuja mensagem cita "token", e o sem-motivo deixou de conectar motivo qualquer; `valorPagoGlosa` em **centavos**; o id do corpo é o da linha de **conversão** (`produtoConvercao`/`taxaConvercao`/`servicoConversao`), apesar do nome `ProdutoAtendimentoId` | 401 nestas rotas | conferir o motivo em `GET /faturamento/glosas/motivos` |
| `POST /grades-equipamento`, `PUT` e `DELETE /grades-equipamento/{id}` | **corrigido 28/09 17:43** (gravavam certo e devolviam 500) — o Swagger de 15/12 ainda mostra "Bug conhecido" (texto desatualizado, código corrigido) | 500 nestas rotas | se ainda vier 500: reler com `GET /grades-equipamento?equipamentoId=…` antes de repetir |
| `PUT /grades-colaborador/{id}` | o `{id}` do caminho é **ignorado**; o corpo é **lista direta** e cada item leva o próprio `id`. Grade inexistente vira **500**, não 404 | 500 | conferir o `id` no corpo antes; reler depois |
| `POST /tabelas-preco/produtos` | **corrigido 28/09 17:43** (respondia antes de gravar; o `/bulk` gravava sem converter para centavos) | — | seguir relendo depois (ritual); conferir o que foi gravado antes — [F006](../faq-ias/F006-conferir-gravacoes-anteriores-a-28-09.md) |
| `GET /agendamentos/motivo-cancelamento` | **corrigido no Swagger de 15/12/2026**: devolve só motivos ativos, com `origem` (PACIENTE/PROFISSIONAL/CLINICA) e `exigeDescricao` (mande `descricao` ao cancelar). Antes: 200 com o número `401` no corpo | corpo = `401` (versão antiga) | o cliente segue levantando `ErroRabi` se o corpo vier `401` |
| `GET /estoque/historico/{id}` | sem paginação real (histórico completo do produto) | resposta grande | usar por produto, com cuidado |
| `POST /atendimentos` | grava sempre a data/hora de **agora** | data do atendimento = hoje | em seguida `PUT /atendimentos/{id}` com `horarioInicio` real e `responsavelId` (repita `pacienteId`/`empresaId`) |
| `PUT /parametros/desconto`, `PUT /parametros/financeiro` | atualizam "a primeira linha que existir" (`findFirst` sem filtro) | — | GET antes e depois |
| `GET /orcamentos` | o **formato do item muda** conforme `pacienteId` é informado ou não; sem `pacienteId`, a página é filtrada depois de paginar | itens com campos diferentes; `dados` menor que `pageSize` | tratar os dois formatos; percorrer por `totalPages` |

## 3. Pontos de atenção que não são defeito, mas derrubam scripts

- Respostas sem configuração: `0` cru (`/parametros/orcamento`), `null` com 200
  (`/parametros/acolhimento`, `/servicos-online`, `/termo`). `GET /parametros/desconto` sem configuração: desde
  27/11/2026 responde **200** `{configurado:false, descontoNivel1..3:0, …}` (antes 404).
- `POST /taxas` responde 200 (não 201); vários `PUT` respondem 202.
- `registroANS` (criação) × `codigoANS` (atualização) no convênio; `somarItems` (escrita)
  × `somarItens` (leitura) no serviço.
- UF por extenso em operadora e colaborador (sigla dá 404).
- `GET /faturamento/guias/pacientes` limitado a 50 por padrão.

## 4. Como a sessão da clínica reporta um defeito novo

1. Reproduza **só com leitura**, se possível. Guarde a resposta (sem dado pessoal e sem a
   chave) em `provas/`.
2. Registre em `historico/APRENDIZADOS.md` da clínica.
3. Se servir a todas as clínicas, sugira ao mantenedor do kit (issue no repo do kit, **sem
   dado da clínica**) — ele atualiza este arquivo e, se for o caso, o `cliente.py`.
4. Depois de cada atualização do Swagger (`python3 ferramentas/rabi_api/atualizar_spec.py`),
   o mantenedor revisa este quadro: `grep -rn -i "reportado\|bug conhecido" conhecimento/api-externa/rotas/`.
