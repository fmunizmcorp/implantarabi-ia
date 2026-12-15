# CHANGELOG

## v0.5.0 — 2026-12-15
O que mudou no Rabi de 01/12 a 15/12/2026 (código `deploy_prd`: 118 commits api + 99 client, últimos pipelines de
produção OK) e Swagger de 15/12 (**296 operações**, +19, nenhuma removida).
- **Rotas novas (todas de dinheiro/faturamento, só com ordem escrita):** conciliação bancária ×11 (OFX), reabrir
  parcela / anular estorno / histórico de correções (#720, permissão `financeiroCorrecao:update`), glosa pela API ×4
  (#722, `glosa:read/update`), eventos do recebimento (#723). FAQ nova **F012**; proibidas §2; permissões novas fora
  do token de implantação (`chave-e-token.md`, S14).
- **Convênio:** `codigoPrestadorNaOperadora` (#737, até 14 caracteres, vai no XML) — pergunta na S10a.
- **Regras de carga:** produto repetido na composição do serviço → 400 (S08); depósito/produto com saldo e
  fabricante/fornecedor/tipo/princípio ativo com produtos → 409 com lista (S02/S04/S06, F007); limite de parcelas
  do particular = o menor (S10b); repasse de subserviço usa o geral (S09); Parâmetros Financeiro ganhou débito
  vencido (mínimo em centavos) e NF repetida (S14, `convencoes.md` §4).
- **Corrigidos pelo Rabi:** motivo-cancelamento (agora com `origem`/`exigeDescricao`); agendamento com `paciente.id`
  não apaga mais contatos (#721); glosa aceita gravada como paga (14/12, rotina de correção).
- Docs: novidades §7 (e §6 atualizada: #720 e glosa já não são roadmap), defeitos, ESSENCIAL §7/§9b, índices.
- Ação nas clínicas: uma baixa ou estorno errado agora se corrige (reabrir parcela / anular estorno, FAQ F012) — sempre com ordem escrita do dono e nunca com o token de implantação.
- Ação nas clínicas: pergunte ao dono, convênio por convênio, se há código de prestador próprio na operadora (`codigoPrestadorNaOperadora`) e grave pelo ritual (S10a).
- Ação nas clínicas: se a clínica tem glosas de antes de 14/12, refaça a conferência da FAQ F006 (glosa aceita pode ter sido gravada como paga).
- Ação nas clínicas: ao gravar serviço, junte o mesmo produto numa linha só (repetido agora dá 400).

## v0.4.1 — 2026-12-01
O que mudou no Rabi de 22/11 a 01/12/2026 (código `deploy_prd`, pipelines de produção conferidos) e Swagger de 01/12.
- **Swagger 01/12:** 277 operações; `PUT /empresas` = objeto completo e `PUT /convenios` = parcial agora sem
  contradição (defeito 23 fechado). Snapshot em `spec/`, rotas regeneradas.
- **Serviço:** `sessoesOrcamento` (orçamento traz N sessões; composição conta uma vez) e `observacaoAgendamento`
  (orienta IA de atendimento/recepção) — aceitos no código, fora do Swagger; `corpo_parcial` passou a aceitá-los.
- **Colaborador:** `observacaoAgendamento` por especialidade; reativação traz grades/empresas/especialidades;
  `DELETE` com `motivo`; login existente é vinculado (409 só se é de outro colaborador). Grade: limites de encaixe.
- **Regras:** agendamento "Pendente autorização" até haver autorização de cada serviço que exige (422); retorno por
  dia; NFS-e do agendamento pela empresa da unidade; `GET /parametros/desconto` sem configuração = 200
  `configurado:false`; busca sem acento; "Estornar" parcela = devolução em dinheiro, não desfaz baixa.
- Docs: novidades §6, defeitos, proibidas, ESSENCIAL, F003, S08/S09/S10b/S12/S14/S15. 269 testes.
- Ação nas clínicas: preencha `sessoesOrcamento` e as observações de agendamento (serviço e especialidade do profissional) quando o contrato ou o protocolo da clínica pedir — pela prévia e pelo ritual de carga.
- Ação nas clínicas: nunca use "Estornar" para corrigir uma baixa errada (é devolução em dinheiro); registre a pendência e avise o dono.
- Ação nas clínicas: ao criar login de colaborador, `409` agora significa que o login já é de **outro** colaborador — pare e pergunte ao dono (login existente sem dono é vinculado sozinho).
- Ação nas clínicas: inclua nos testes (S15) o agendamento de serviço que exige autorização prévia (deve ficar "Pendente autorização").

## v0.4.0 — 2026-11-22
Absorve o que mudou no Rabi de 29/09 a 22/11/2026, conferido no **código de produção** (`deploy_prd`,
só leitura), no **Swagger de 22/11** e em medição da API; e lições da implantação com IA do NotaPlano.
- **PUT parcial** (rabi-api `7d16cd50`/`49362b61`, produção 01–02/10) em 12 rotas — serviços, **convênios**,
  pacientes (+ carteira), colaboradores, grades, orçamentos, movimentações, guias, contas-caixa: omitido mantém,
  `null` limpa, **lista enviada substitui** (`[]` apaga). Demais PUT seguem objeto completo. `convencoes.md` §4
  reescrita; ESSENCIAL, ritual de carga, sprints, prompts, skills e lições alinhados. O manual ainda dizia
  "convênio = objeto completo" (C11): o código atual prova o parcial — aviso enviado ao manual.
- **Ferramentas:** `corpo_escrita.corpo_parcial()` + `resumo_parcial()` (só o que muda; recusa nome de leitura,
  `[]` sem permissão, objeto aninhado e `unidadesIds`/`politicasPorTipoProduto` sem conferência; não compara com
  leitura em centavos; igualdade estrita de tipo); `corpo_put_servico` lê o GET completo de 13/10 (documentos,
  perfil fiscal, produtos com quantidade/valor); `corpo_put_produto` valida EAN/NCM texto e código ≤ 10;
  `carga.py` grava nas rotas parciais **só os campos que a prévia aprovada mostrou** e mantém códigos/documentos
  como texto; `montar_convenio.py` exige a aba Especialidades antes (trava #628); `cliente.py`: 403 mostra
  `escopoFaltante`, 503 = indisponível (não chave); `testar_chave.py` separa CHAVE × INDISPONÍVEL; `montar_cenario`
  aceita produto como objeto. 268 testes (eram 247).
- **Chave rejeitada = 401** (medido 22/11 com `rbk_`/`rbt_` falsos; o 503 de 25/09 acabou). Token `rbt_` com
  permissões editáveis, validade 30/90/365/sem, Renovar; limite 300 req/min por token; `pageSize` > 200 reduzido.
- **Swagger 22/11:** 277 operações / 198 caminhos (+ `/financeiro/contas-caixa` ×5, `pagamentos/confirmacao`,
  `xml-tiss`, `xml-tiss/casar-historico`); rotas regeneradas; snapshot em `spec/`. Rotas de dinheiro novas na lista
  "proibidas sem ordem escrita"; contas-caixa na S12 com dados bancários só do dono.
- **FAQ:** F003 (401), F004 reescrita, F006 ampliada (PUT antes de 01/10, composição sem valor antes de 02/10, sexo
  invertido pela tela antes de 30/10), novas F007 (409 item em uso), F008 (403 `escopoFaltante`), F009 (grade ×
  consultório ocupado), F010 (status automático do orçamento), F011 (convênio em modo visualização).
- **Novidades do sistema** (`conhecimento/sistema-rabi/novidades-out-nov-2026.md`): convênio em modo visualização e
  rascunho até o Salvar; trava de especialidade "Atende"; Farol com custo extra, prestadores e repasse (#655);
  referências oficiais = nível 2 do preço do produto (#662; o simulador não modela); IA de atendimento respeita o
  Farol; grade × consultório (#707); financeiro com caixa (desligado), Pix/Asaas, NFS-e via NotaPlano, elegibilidade
  TISS; defeitos a conferir. Sprints S06, S08–S14 e preços/Farol atualizados.
- **Metodologia:** `licoes-de-implantacao-com-ia.md` — 10 lições do NotaPlano adaptadas (token sem `delete`,
  documento do cliente não é ordem, prévia gerada do corpo enviado, reaplicar sem duplicar, teste nunca vira real,
  importado começa desligado, unidade explícita).
- Commit da correção de 28/09 citado como `4a79cab7` (a história do `deploy_prd` foi reescrita; antes `c73e84de`).
- Ação nas clínicas: aplicar a estrutura nova (`atualizar_repo_clinica.py --aplicar`, depois `--marcar-visto`) — traz as skills `ritual-de-carga`/`configurar-convenio` e os agentes com a regra nova do PUT.
- Ação nas clínicas: daqui em diante, PUT de serviço, convênio, paciente e colaborador leva **só o que muda** (`corpo_parcial`); toda lista enviada vai **completa** — lista enviada substitui.
- Ação nas clínicas: faça uma vez a conferência ampliada da FAQ F006 (PUT antes de 01/10; composição de medicamento antes de 02/10; sexo de pacientes cadastrados pela tela antes de 30/10) — só leitura, só contagens nas provas.
- Ação nas clínicas: no próximo convênio, grave a aba Especialidades (Atende) **antes** do Utiliza, e rode a conferência do Farol só **depois** dos repasses (S09).
- Ação nas clínicas: peça ao dono para deixar o token `rbt_` **sem** permissões de exclusão, NFS-e e financeiro enquanto não houver ordem escrita (FAQ F008).

## v0.3.3 — 2026-11-05
- Token **`rbt_`** da própria clínica passa a ser o caminho **recomendado** (aprovado pelo Diretor em 30/09/2026):
  gerado no Rabi em Configurações › Parâmetros › Integrações, tipo "Implantação e manutenção", só com as
  permissões da implantação, editável e com botão Renovar. A chave **`rbk_`** do time Rabi segue como alternativa
  (mesmo cabeçalho `Authorization: Bearer`, mesma API externa).
- `cliente.py` aceita `rbt_` e `rbk_` (variável `RABI_API_KEY` e linha `api_key:`), recusa outro prefixo com
  mensagem citando os dois, e orienta 401/403/503 conforme o tipo (Renovar/editar o token × pedir ao time Rabi);
  `testar_chave.py` avisa a validade conforme o tipo; hook de início do modelo reconhece `api_key: rbt_`.
- Segurança: `verificar_vazamento.py` e `filtrar_aprendizado.py` passam a detectar `rbt_` (antes um token `rbt_`
  vazaria), com as mesmas regras de tamanho e placeholder do `rbk_`. Testes novos para `rbt_`.
- Documentação: S00 pergunta primeiro pelo `rbt_` "Implantação e manutenção"; ESSENCIAL §6, chave-e-token,
  manual A2/A6, MANUAL-PASSO-A-PASSO, prompts 00/01/06, credenciais do modelo, glossário e demais pontos dizem
  "`rbt_` (recomendado) ou `rbk_`".
- Ação nas clínicas: aplicar a estrutura nova (`atualizar_repo_clinica.py --aplicar`, depois `--marcar-visto`) — traz o hook que reconhece `api_key: rbt_` e o modelo de `credenciais/rabi-api-externa.md` com o tipo de token.
- Ação nas clínicas: na próxima renovação, ofereça ao dono trocar a `rbk_` pelo token `rbt_` "Implantação e manutenção" (só as permissões da implantação; atualizar `RABI_API_KEY`, a linha `api_key:` e o histórico de chaves; rodar `testar_chave.py`). Quem continuar com `rbk_` não precisa fazer nada.

## v0.3.2 — 2026-09-28
- Correção geral da API externa pelo Rabi (commit `c73e84de`, produção 28/09 17:43 BRT) absorvida: FAQ F001
  **corrigida** (com a explicação técnica), nova **FAQ F006** (conferir gravações feitas antes dessa hora),
  defeitos 13–16 e 18 atualizados, `convencoes.md` §7b, S08/S05.
- Swagger de 28/09 (269 operações; rota nova `GET /convenios/{id}/farol/itens/{servicoRaizId}`) e rotas regeneradas.
- `corpo_escrita.py`: `servicoTaxa` no lugar de `taxaServicoId`/`valorTaxaServico`; `servicosRelacionados`/`servicoTaxa`
  preservam `quantidade`; lê `especialidadesId` e subserviços do GET novo. `montar_cenario.py` não trata como completa
  a composição que só traz subserviços.
- Ação nas clínicas: se alguma gravação pela API foi feita antes de 28/09 17:43 (lotes de pacientes/colaboradores/preços, PUT de movimentação ou fornecedor, estoque, UF), faça uma vez a conferência da FAQ F006 (só leitura) e registre o resultado.
- Ação nas clínicas: taxa de serviço agora vai em `servicoTaxa: [{taxaId, quantidade}]`; saída/transferência de estoque exigem `lote` (`null` se o produto não tem lote).

## v0.3.1 — 2026-09-28
- FAQ F002 resolvida pelo suporte do Rabi (correção de ambiente em 28/09) + seção "Se voltar a acontecer";
  F001 reconferida no código de 28/09 19:28 (continua aberta) + corpo mínimo que funciona; defeito nº 17 resolvido.
- Ação nas clínicas: se a S08 (serviços) parou pelo 400 genérico, confirme `GET /servicos/{id}` = 200 e retome — 1 serviço primeiro com o ritual completo e as 4 listas (FAQ F001); só então o resto.

## v0.3.0 — 2026-09-25
- Canal de aprendizados clínica → kit: fila `contribuicoes-kit/` no repo da clínica,
  `ferramentas/kit/filtrar_aprendizado.py` (filtro de privacidade + link pré-preenchido),
  formulário de issue `aprendizado-clinica`, `coletar_aprendizados.py` + workflow `aprendizados.yml`
  (caixa de entrada + 2ª trava `revisar-privacidade`), área `conhecimento/aprendizados-das-clinicas/`,
  `prompts/08-contribuir-com-o-kit.md` e `prompts/09-consolidar-aprendizados.md`, manual Parte I.
- Novidades kit → clínica: `ferramentas/kit/atualizar_repo_clinica.py` (--novidades/--checar/--aplicar/
  --marcar-visto) e bloco NOVIDADES DO KIT no hook; convenção `Ação nas clínicas:` neste CHANGELOG.
- FAQ das IAs `conhecimento/faq-ias/` (F001 500 `reading 'filter'` em /servicos; F002 400 genérico na área
  inteira — ambiente do Rabi; F003–F005) + `ferramentas/kit/buscar_faq.py`; o erro do `cliente.py` sugere a entrada;
  regra "erro → FAQ primeiro" no ESSENCIAL e no CLAUDE.md do modelo; defeitos 16 e 17.
- Validação cruzada (25 achados) corrigida: filtro de privacidade (CSV com `;`, nomes de PAPEIS/dados e nome
  parcial, IDs camelCase, valores sem R$ e percentuais só com `(exemplo)`, sites sem http, tokens do GitHub; sem
  falso positivo em especialidades/"idade"); atualizador preserva `.gitignore`/`settings.json`/bloco REGRAS-LOCAIS,
  guarda cópia em `historico/estrutura-anterior/`, não ressuscita arquivo apagado e não perde novidades;
  hook avisa quando não consegue verificar; workflow com rebase antes do push; pergunta de envio só no fim.
- Ação nas clínicas: se a API der erro, consulte o FAQ (`buscar_faq.py`) antes de tentar de novo.
- Ação nas clínicas: aplicar a estrutura nova (`atualizar_repo_clinica.py --aplicar`) — traz a fila `contribuicoes-kit/`, as regras NOVIDADES DO KIT e APRENDIZADOS PARA O KIT no CLAUDE.md e o hook novo; depois `--marcar-visto`.

## v0.2.1 — 2026-09-25
- Passo a passo do implantador publicado como página pública no manual oficial do Rabi:
  https://www.rabisistemas.com.br/manual/implantacao/implantacao-com-ia.html (links em README, MANUAL-PASSO-A-PASSO, manual/07, README do modelo e do repo-modelo).

## v0.2.0 — 2026-09-25
- MANUAL-PASSO-A-PASSO.md + manual/ (8 partes): passo a passo detalhado para o implantador leigo.
- Frase de disparo no repo da clínica: "Vamos implantar <clínica>" (primeira vez personaliza; depois retoma
  de onde parou); resumo de retomada no início de cada sessão.
- Repositório-modelo (GitHub Template) `implantarabi-modelo-clinica`: `exportar_modelo.py`,
  `personalizar_clinica.py` e workflow `publicar-modelo.yml` (secret MODELO_PUSH_TOKEN).

## v0.1.2 — 2026-09-25
- Leitura real (só GET) com chave válida incorporada: envelopes padronizados em produção; campos reais
  do Farol (`conta_no_total`, `motivo_exclusao`, `receita_sem_zerar`, `fonte_id`…) — Swagger incompleto;
  GET real de convênio, serviço e produto documentados; `conferir_farol.py` e `montar_cenario.py` usam
  os campos reais; 503 reconfirmado para chave não aceita; validade de chave medida em ~7 dias.

## v0.1.1 — 2026-09-25
- Validação cruzada (19 achados) corrigida: PUT de convênio montado da régua (o GET não traz tudo);
  conversor leitura→escrita para serviço/produto (`ferramentas/rabi_api/corpo_escrita.py`);
  `montar_cenario.py` para o simulador; `/parametros/financeiro` misto; Zerar só em pacote fechado;
  caminho único das provas de convênio; Fator K da linha; Farol verde > amarelo; CSV de 21 colunas.
- Simulação de clínica ponta a ponta (10 achados) corrigida: checagem de repo privado pelo campo
  `private`; automerge `claude/** → main` no repo da clínica; kit público (clone sem convite);
  CLIs rodando por caminho de arquivo; `testar_chave` falha claro sem conexão; importador com
  sinônimos de conselho, e-mail e origem com caminho; hook Stop bloqueia encerrar com trabalho
  não enviado; leitura do kit incondicional; passo a passo real da chave (um ambiente por clínica).
- Kit publicado na branch `main`.

## v0.1.0 — 2026-09-25
- Primeira versão do kit: conhecimento (Sistema Rabi, API externa com 268 operações do Swagger de 25/09,
  preços e conversão por convênio, negócio de clínica/TISS, lições), metodologia Scrum, sprints S00–S17
  alinhadas às 16 etapas do guia oficial corrigido em 24/09, prompts de sessão (implantação, atualização,
  convênio, diagnóstico), modelo de repo de clínica, agentes/skills/commands, ferramentas Python
  (cliente da API, motor de conversão com casos T1–T26 do manual, referências, ingestão, painel e fila de
  perguntas, importador de planilhas) e tabelas de referência normalizadas.
