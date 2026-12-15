# F012 — Baixa ou estorno lançado por engano (reabrir parcela / anular estorno)

- **Rotas:** POST /financeiro/duplicatas/{id}/reabrir · POST /financeiro/estornos/{id}/anular · GET /financeiro/duplicatas/{id}/correcoes
- **Status HTTP:** 409 | 403 | 400
- **Mensagem contém:** baixa errada | baixa por engano | reabrir | estorno | anular | financeiroCorrecao
- **Causa:** até 01/12/2026 não havia como desfazer uma baixa errada ("Estornar" é devolução em dinheiro e cria
  uma saída). Swagger de 15/12/2026 (#720): **reabrir** a parcela desfaz a baixa **sem** lançar dinheiro;
  **anular** desfaz um estorno lançado por engano (a parcela continua paga)
- **Status:** disponível pela API (permissão `financeiroCorrecao:update`; o `responsavelId` precisa ter permissão de
  estornar). **Só com ordem escrita do dono** — é dinheiro
- **Origem:** Swagger de 15/12/2026

## O que fazer
0. Corpo dos dois POST: `{responsavelId, motivo}` — `motivo` com **no mínimo 5 caracteres**; sem eles, **400**.
   O GET `/correcoes` pede `financeiro:read`; nele o `antes` vem em **centavos** e o valor do estorno em reais.
1. Leia o histórico: `GET /financeiro/duplicatas/{id}/correcoes` (estornos com o `id` usado para anular; reaberturas
   com a parcela como estava).
2. Estorno errado → `POST /financeiro/estornos/{id}/anular` (o `id` é o do **estorno**, não o da saída). A parcela
   original segue paga.
3. Baixa errada → `POST /financeiro/duplicatas/{id}/reabrir` (parcela volta para em aberto). Depois dê a baixa certa
   no título certo (`PUT /financeiro/movimentacoes/{id}`).
4. 409 explica o bloqueio: parcela não paga; com estorno lançado (anule antes); baixada pelo Recebimentos de convênio
   (use o "Estornar baixa" de lá); encerrada por glosa aceita; paga por link (Asaas); conciliada com o extrato
   (desfaça a conciliação antes); em sessão de caixa já conferida (reabra a sessão). No **anular**: estorno já
   anulado, saída já conciliada, sessão de caixa conferida ou crédito do paciente já usado.
5. 403 = falta `financeiroCorrecao:update` no token ou o `responsavelId` não pode estornar (FAQ F008).

## O que NÃO fazer
Nunca use "Estornar" para corrigir baixa (é devolução em dinheiro). Nunca reabra/anule sem ordem escrita, prévia
e foto antes/depois. Não peça `financeiroCorrecao:update` no token de implantação "por via das dúvidas".
