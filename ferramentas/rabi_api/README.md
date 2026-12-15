# `rabi_api` — cliente da API externa do Rabi (só biblioteca padrão)

> **Fonte:** Swagger https://api.rabisistemas.com.br/external-docs/ · manual https://www.rabisistemas.com.br/manual/api-externa/ · **Conferido em:** 2026-09-25
> **Vale para:** produção (Swagger de 25/09/2026) · **Kit:** v0.1.0

Tudo roda da **raiz do repo**, pelo caminho do arquivo. No repo da clínica (kit em
`.kit/`): `python3 .kit/ferramentas/rabi_api/<modulo>.py` — os caminhos (`provas/…`,
`credenciais/…`) continuam relativos à raiz da clínica. No próprio kit (mantenedor),
tire o `.kit/`: `python3 ferramentas/rabi_api/<modulo>.py`.
Python 3.11, sem `pip install`.

## 1. Chave e ambiente

Ordem de busca: `RABI_API_KEY` (segredo de ambiente do Claude web) → linha
`api_key: rbt_...` (token da clínica, recomendado) ou `api_key: rbk_...` (chave do time Rabi) em `credenciais/rabi-api-externa.md` (procurado na pasta atual e nas de
cima) → erro `ChaveAusente` com instruções. Base: `RABI_API_BASE` ou produção
(`https://api.rabisistemas.com.br/api/v1/integrations`). Homologação:
`RABI_API_BASE=https://api.hmg.rabisistemas.dev/api/v1/integrations`.
Aceita os dois prefixos (`rbt_`, `rbk_`); outro prefixo → `ChaveInvalida`.
A chave **nunca** é impressa (aparece como `rbt_…abcd` / `rbk_…abcd`). Detalhes:
`conhecimento/api-externa/chave-e-token.md`.

## 2. Testar a chave (sempre no começo)

```bash
python3 .kit/ferramentas/rabi_api/testar_chave.py --saida provas/S00/teste-chave-2026-10-01.md
```
Tabela área → OK / SEM PERMISSÃO / CHAVE, validade e dias restantes (alerta < 15).
Sai com código 1 se a chave foi recusada (401/503) — sem repetir em loop.

## 3. Usar o cliente

```python
from ferramentas.rabi_api.cliente import ClienteRabi, ErroRabi, resumo_lote

c = ClienteRabi()                                  # chave e base automáticas
empresas = c.ler_tudo("/empresas")                 # todas as páginas, total conferido
servicos = c.ler_tudo("/servicos", {"ativo": True})
print(c.ultima_leitura)                            # lidos, total, páginas, formato do envelope
um = c.get("/servicos/46")                         # falha se status≠2xx ou corpo vazio

# PUT PARCIAL (desde 01–02/10/2026) em serviço, convênio, paciente, colaborador, grades…:
# mande só o que muda, com os nomes de ESCRITA; lista enviada substitui ([] apaga).
from ferramentas.rabi_api.corpo_escrita import corpo_parcial, resumo_parcial, corpo_put_produto
atual = c.get("/servicos/46")
corpo = corpo_parcial("servicos", {"valor": 40.0}, leitura=atual)   # recusa nome de leitura e []
print(resumo_parcial(corpo, "servicos"))                           # vai na prévia
# PUT de produto (e demais rotas que não declaram) SOBRESCREVE: objeto completo
corpo_prod = corpo_put_produto(c.get("/produtos/7"), complementos={"prazoDeReposicao": 5})
c.put("/servicos/46", corpo)                       # depois: GET e diff de TODOS os campos

# lote: fatia no limite, lê 207 por indice, devolve o que reenviar
rel = c.enviar_lote("/produtos/bulk", "produtos", lista_de_produtos, tamanho=50)
print(resumo_lote(rel)); pendentes = rel["reenviar"]   # só ERRO/NAO_PROCESSADO

# abas do convênio (upsert, até 200; colaboradores até 100)
c.enviar_lote("/convenios/12/servicos", "servicos", itens, tamanho=200, metodo="PUT")

print(c.validade, c.dias_restantes())              # X-ApiKey-Expires-At
```

Exceções: `ChaveAusente`, `ChaveInvalida` (401, ou 503 que persiste), `SemPermissao` (403,
diz a permissão), `LeituraIncompleta` (lidos ≠ total), `FormatoInesperado`, e `ErroRabi`
para o resto (tem `.status`, `.corpo`, `.mensagem_servidor()`). 429: espera 5/10/20 s e
tenta de novo (máx. 3). Rotas em que 401 é defeito conhecido (não chave) viram `ErroRabi`
com explicação.

Conversor leitura → escrita: `corpo_escrita.py` (`corpo_put_servico`, `corpo_put_produto`).
Todo campo do schema de escrita precisa ser resolvido pela leitura ou por `complementos`
(`None` explícito = limpar); senão levanta `CampoDeEscritaAusente` com a lista. Não há
conversor de colaborador (o GET não traz conselho, repasse etc.): monte o corpo do repo.
Forma real medida em 25/09/2026: o `GET /servicos/{id}` **não traz** composição nem
especialidades (sempre por `complementos`, do dicionário de IDs / da prova da criação); o
`GET /produtos/{id}` traz fabricante, tipo, unidade e depósito aninhados (o conversor tira o id).
Convênio (`PUT /convenios/{id}`): o GET real serve de base (datas, prazos, `exigirToken`),
mas `unidadesIds`, `politicasPorTipoProduto` e `fatorK` não vêm e alguns nomes mudam — ver
`conhecimento/api-externa/convencoes.md` §4.2.

## 4. Foto e diff (ritual de toda gravação)

```bash
P=provas/S05/taxas/2026-10-01
python3 .kit/ferramentas/rabi_api/foto.py antes  --caminho /taxas --param ativo=true --destino $P
# … prévia, aprovação, gravação …
python3 .kit/ferramentas/rabi_api/foto.py depois --caminho /taxas --param ativo=true --destino $P
python3 .kit/ferramentas/rabi_api/foto.py diff --destino $P        # grava $P/diff.txt
```
Em Python: `foto(c, caminho, destino, "antes")` e `diff(antes_json, depois_json)`.
Dados pessoais (CPF, e-mail, telefone, nascimento…; e o nome em pacientes, atendimentos,
agenda, orçamentos e tomadores) saem mascarados. `--unico` = GET sem paginar.

## 5. Atualizar o spec (mantenedor do kit)

```bash
python3 ferramentas/rabi_api/atualizar_spec.py --relatorio historico/mudancas-swagger.md
```
Baixa `swagger-ui-init.js`, extrai `swaggerDoc`, salva `spec/openapi-AAAA-MM-DD.json` (só se
mudou), lista operações adicionadas/removidas/alteradas e regenera `rotas/`. Offline:
`--arquivo-js caminho.js`. Só o gerador: `python3 ferramentas/rabi_api/gerar_rotas.py`.
Se o proxy exigir certificado próprio, defina `SSL_CERT_FILE`.

## 6. Testes

```bash
python3 -m pytest ferramentas/rabi_api -q
```
Servidor HTTP falso local (sem rede): envelopes, paginação, 207, 429, 401/403/503, corpo
vazio, máscara; e o gerador conferindo as 268 operações (spec de 25/09) as 277 (spec de 22/11) e as 296 (spec de 15/12).
