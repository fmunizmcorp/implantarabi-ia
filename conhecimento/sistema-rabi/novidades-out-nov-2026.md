# O que mudou no Rabi de 29/09 a 01/12/2026 — impacto na implantação

> **Fonte:** manual oficial (https://www.rabisistemas.com.br/manual/ — atualizacoes-2026, regras-de-negocio, api-externa, demandas D-37 a D-54, conferidas pela equipe do manual contra o código de produção `deploy_prd`) · Swagger de 22/11/2026 e de 01/12/2026 (`../api-externa/spec/openapi-2026-11-22.json`, `openapi-2026-12-01.json`) · medição da API em 22/11 · **Conferido em:** 2026-12-01 (§6: código `deploy_prd` de 22/11 a 01/12, pipelines de produção conferidos)
> **Vale para:** produção em 01/12/2026 · **Kit:** v0.4.1

Leia antes de qualquer sprint se a clínica começou (ou parou) antes de novembro: várias telas e
regras mudaram. O que não tem data de produção aqui é **roadmap** — não prometa.

## 1. API externa (o que muda no trabalho da IA)

| Desde | O que mudou | Efeito no kit |
|---|---|---|
| 01–02/10 | **PUT parcial** (#634; rabi-api `7d16cd50`/`49362b61`) em serviços, **convênios**, orçamentos, pacientes (+carteira), colaboradores, grades, movimentações, guias e contas-caixa (18/11): omitido mantém · `null` limpa · lista omitida mantém · **lista enviada substitui** (`[]` apaga) | [convencoes.md §4](../api-externa/convencoes.md) e FAQ F004 reescritas |
| 02/10 | Token `rbt_` com permissões **editáveis** (sem trocar o valor), validade 30/90/365 dias ou sem; 403 traz `escopoFaltante` | [chave-e-token.md](../api-externa/chave-e-token.md), FAQ F008 |
| 02/10 | Inativar produto/taxa usado em serviço ativo → **409** com a lista (#626) | FAQ F007 |
| 13/10 | Serviço: campos `documentos` (documentos obrigatórios) e `perfilFiscalId`; o GET do serviço passa a trazer produtos, equipamentos, taxas e documentos com os nomes do PUT | S08; `corpo_escrita.py` |
| 13/10 | Produto: `codigoEAN` texto 8/12/13/14 dígitos, `codigoNCM` texto 8 dígitos (número perde zero à esquerda), `codigoProduto` até 10 caracteres (TISS); `priceType1..3` em **reais** nas duas rotas da tabela interna | S06; `corpo_escrita.py` avisa |
| 13/10 | Repasse do colaborador: item vazio = **linha geral** daquele tipo (no máximo uma por tipo) (#643) | S09 |
| 13/10 | Paciente: `nomeSocial` (o `nome` é o nome civil) | S13 |
| 13/10–19/11 | Rotas novas: `POST /financeiro/pagamentos/confirmacao`, `POST /financeiro/xml-tiss`, `.../casar-historico`, `/financeiro/contas-caixa` (5 operações) — Swagger 277 operações | contas-caixa entra na S12; as de dinheiro são [proibidas sem ordem](../api-externa/proibidas-sem-ordem-escrita.md) |
| 22/11 (medido) | Chave/token rejeitado = **401** "Token de integração inválido, revogado ou expirado." (até 25/09 era 503) | FAQ F003, `cliente.py` |

## 2. Convênio, preços e Farol

- **Tela do convênio em modo visualização** (29/09, #632) — Liberar para edição → alterar → Salvar
  no cabeçalho; desde 01/10 as abas Planos, Especialidades, Produtos, Serviços e Taxas ficam em
  **rascunho até o Salvar** (Colaboradores, Custos extras, Farol e Dados Fiscais ficam fora); botão
  **Histórico** por subaba (#638). Ações em massa (Selecionar/Desmarcar todos, Copiar, Importar)
  gravam na hora. FAQ F011.
- **Ainda evitar na tela** (manual, 02/10): "Selecionar/Desmarcar todos" na aba Serviços só mexe no
  Utiliza, qualquer que seja a coluna escolhida; **não usar "Copiar convênio"** até o Rabi confirmar
  a correção. Defeitos que apagavam valor convertido, autorização ou prazo ao salvar foram corrigidos
  em 02/10 (#639/#654).
- **Coluna Atende** (#628): serviço de especialidade que o convênio não atende fica "Não atendida" e
  não aceita Utiliza. A trava no agendamento/orçamento está **desligada desde 06/10** (temporário),
  mas segue valendo no cadastro do convênio, na API externa e na IA de atendimento (TalkMe) —
  **cadastre as especialidades do convênio** de qualquer jeito.
- **Farol com todos os custos** (12/10, #655): custo = produtos + custo extra do convênio +
  prestadores ("Serviços extras") + repasse do profissional (sem profissional definido, o **maior**
  repasse entre quem atende o serviço e aceita o convênio). Sem cor só com custo total 0; roxo com
  produto de custo 0; no limite exato do vermelho = amarelo. O bloqueio pelos custos novos nasce
  **desligado** (Parâmetros › Orçamento › "Custos extras … também bloqueiam"; antes, botão "Ver
  serviços que mudam de cor"). **Consequência na ordem:** a conferência do Farol (S11) fica completa
  só **depois** de cadastrar repasses e custos extras.
- **Referências oficiais de produto — 1ª fase** (15/10, #662): menu Estoque › Referências oficiais
  (SIMPRO, Brasíndice, CMED, TUSS…), aba no produto (código na publicação, fator de conversão) e,
  no convênio (aba Dados), o bloco **Referências oficiais por tipo de produto**. Nasce o **nível 2**
  da cadeia do produto: conversão do produto no convênio > **referência oficial** > política de
  preço/cadastro. Sem esse bloco no convênio, nada muda. A **importação por planilha foi retirada
  da tela** em 15/10 — carga de preços do nível 2 hoje depende do time Rabi. O simulador do kit
  **não modela o nível 2**: em convênio com o bloco preenchido, confie no Farol real
  ([../precos-e-conversao/04-arvore-produto-politica-fatork.md](../precos-e-conversao/04-arvore-produto-politica-fatork.md)).
- **IA de atendimento (TalkMe) e painel de disponibilidade consideram o Farol** (14/10, #664): o
  que o Farol bloqueia ou que exige aprovação não é oferecido pela IA. Um serviço só aparece para a
  IA quando **tudo** fecha: profissional com a especialidade, grade ativa com o serviço aceitando o
  convênio, especialidade "Atende" no convênio, Utiliza no serviço, convênio ativo na unidade e Farol
  liberado (#659/#664).
- Conta de recebimento do convênio é **obrigatória** para gerar contas a receber (12/10).

## 3. Agenda, orçamento e financeiro

- **Grade recusada em consultório ocupado** no mesmo dia/horário (18/11, #707) — FAQ F009.
- **Inativar grade realoca os agendamentos futuros** dela (21/11, #708 parte 1). Inativar/reativar
  colaborador sem perder grades: entregue em 24–25/11 (ver §6).
- **Orçamento:** aprovação da assistência (equipe clínica com registro de conselho) obrigatória
  para agendar (18/11, #705); status automáticos (Pago, Agendado, Concluído, Renegociado, Vencido)
  já aparecem, mas a troca automática está **desligada** em produção (#656, conferido 05/11).
- **Financeiro com padrão de controle** (12/10, #650): caixa por atendente (nasce **Desligado**),
  comprovantes, estorno, conciliação por OFX; as 9 ações novas de CONTAS CAIXAS **não são dadas a
  ninguém** automaticamente — incluir no perfil certo na S14.
- **Pix/links de pagamento** (13/10) e Asaas na conta da clínica (06/11) — configuração do dono.
- **NFS-e via NotaPlano por unidade** (30/10), credenciais em Parâmetros › Integrações (03/11):
  configuração fiscal é do dono; **nota de teste é nota real**.
- **Elegibilidade TISS** (15/10, #619): Configurações › integração TISS por operadora + Log de
  integração; permissões TISS_INTEGRACAO / TISS_ELEGIBILIDADE. Envio de lote, autorização e recurso
  por webservice (#620–#623) = roadmap.
- Receituário controlado (SNCR, 22–23/10), alergias e documentos assinados pelo profissional
  (28/10), Memed (30/10) — telas do atendimento; não fazem parte da carga da implantação.

## 4. Defeitos e cuidados que pedem conferência

- **Sexo gravado invertido pela tela até 30/10.** Pacientes cadastrados ou editados pela tela antes
  disso: conferir por amostra (S13) — sem copiar dado pessoal para o repo.
- **Migrações do banco rodam por clínica** e podem falhar numa só (mesma causa do 400 genérico de
  28/09 — FAQ F002). Depois de cada atualização do Rabi, área inteira com 400 = suporte.
- Serviços e pacientes gravados por **PUT antes de 01/10** seguiram a regra antiga (omitido apagava):
  conferência única na FAQ F006.
- Erro técnico na tela agora aparece como "Ocorreu um erro inesperado… (código XXXX)" — peça o
  código ao usuário quando ele relatar erro de tela (13/10).
- Administrador não troca senha/e-mail de quem tem acesso a outra clínica (13/10) — o próprio
  usuário usa "Esqueci minha senha".
- MFA (#602) existe, mas **não é obrigatório**.

## 5. Roadmap (não prometer)

Catálogo de atendimento em tela (#659), status automático do orçamento ligado (#656),
TISS fases 2–4 (#620–#623), app nas lojas (#661/#689), Open Finance (#651, desligado),
#708 completo, importação de referências oficiais por arquivo de cada editora.

## 6. Atualização de 22/11 a 01/12/2026

Fonte: código `deploy_prd` do rabi-api e do rabi-client (todos os pipelines de produção do período
publicados) + Swagger de 01/12/2026 (277 operações, só 2 textos mudaram).

**API externa e cadastros**
- **Serviço — `sessoesOrcamento`** (23/11, `60af8b0f`): nº de sessões que o orçamento traz para o serviço (ex.:
  6 aplicações). A composição conta **uma vez** (itens não se multiplicam pelas sessões), também no Farol do
  orçamento. Aceito no `POST/PUT /servicos` (PUT parcial: omitido mantém; `0`/vazio limpa); **não** está no Swagger.
- **`observacaoAgendamento`** (26/11, `2f46388f`) no serviço e em cada especialidade do colaborador
  (`especialidades[].observacaoAgendamento`): texto livre que orienta a IA de atendimento, a recepção e o
  agendamento online ("trazer exames", "só adultos"). Orienta, **não bloqueia**. Fora do Swagger externo.
- **Colaborador (#708 quase completo, 24–25/11):** `DELETE /colaboradores/{id}` aceita `motivo` (corpo ou
  `?motivo=`) e guarda autor e histórico; reativar (pela tela) traz de volta grades, empresas e especialidades —
  grades com conflito de consultório ou vencidas ficam de fora (`naoReativadas`). O `PUT` da API continua **não**
  reativando colaborador.
- **Login** (27/11, `b2221523`): `POST /colaboradores/{id}/usuario` agora **vincula** um login que já existe
  (mesmo e-mail/usuário) ao colaborador; **409** só quando o login já é de **outro** colaborador (a resposta diz qual).
- **Busca sem acento** (27/11, #709): o Rabi procura nome ignorando acento e maiúscula (paciente, colaborador,
  serviço, produto, convênio) — `GET /produtos?nome=` já usa isso. Menos "não achei" falso no casamento por nome.
- **`GET /parametros/desconto`** sem configuração responde **200** `{configurado:false, descontoNivel1..3:0, …}`
  (antes 404) — 27/11.
- **Instabilidade em 30/11 de manhã** (processo caía em erro de rota assíncrona; corrigido no mesmo dia): 503 nesse
  período foi queda, não chave. Limite por IP (1.200/min) foi desligado ~45 min e voltou.
- Swagger 01/12: `PUT /empresas` = objeto completo, "diferente do `PUT /convenios`, que é parcial" — a contradição
  que o kit registrava (defeito 23) foi corrigida.

**Regras de tela que afetam a implantação e os testes**
- **Agendamento "Pendente autorização"** (26/11): só sai desse status com autorização Autorizada/Agendada de
  **cada** serviço que exige autorização prévia; senão **422** (inclusive confirmação e IA). Confira o "exige
  autorização" dos serviços no convênio (S10) e inclua o cenário nos testes (S15).
- **Encaixe** (30/11): a grade passa a respeitar "máx. encaixes por horário" e "tempo mínimo entre encaixes" —
  preencha de propósito na S09.
- **Retorno** (23/11): o prazo conta por dia; 30/60/90 dias também valem como 1/2/3 meses (o mais favorável).
- **NFS-e do agendamento** (28/11): "Gerar NFS-e" usa a mesma empresa da emissão automática (unidade do
  pagamento antes do local) — o emitente da **unidade** precisa estar configurado (S12).
- **Descontos** (27/11): sem configuração, a tela avisa com atalho — configure Parâmetros › Descontos (S14).
- **Glosa com parcela paga** (01/12): a tela não recusa mais; o que já entrou fica e o saldo vira glosa. Ainda
  **não** há rota de glosa desse tipo na API externa.
- ⚠️ **"Estornar" uma parcela é devolução em dinheiro** (cria saída de caixa) e **não** reabre a parcela. Não há
  como desfazer uma baixa errada pela tela nem pela API ("Reabrir parcela", #720, é roadmap) — nunca use Estornar
  para "corrigir" baixa.

**Roadmap (não prometer):** #720 reabrir parcela/anular estorno; #722 cobrança sem atendimento e glosa sem
movimento de caixa (e rota externa de glosa); #723–#728 recebimentos/lotes/pré-faturamento; #716–#719
pré-acolhimento e check-in por QR; app nas lojas.
