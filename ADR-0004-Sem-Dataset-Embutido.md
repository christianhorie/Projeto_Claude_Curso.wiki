# ADR-0004 — Sem dataset embutido, apenas a geografia

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

- **Status:** Aceito

## Contexto

O cliente exige que o painel **não traga números pré-carregados**: os dados
analisados têm de vir de um CSV escolhido pelo usuário a cada sessão. Isso é
requisito de negócio, não detalhe de implementação.

## Decisão

O único dado embutido é a **geografia** (`window.NITRO_GEO`,
`index.html:1056`): um payload TopoJSON Natural Earth 1:110M usado só para
desenhar o mapa e resolver o join país → continente. Nenhum valor de consumo é
hard-coded. Sem CSV importado, o painel mostra apenas a tela inicial (dropzone)
e a UI principal fica escondida até `load()` popular `S.rows`
(`index.html:2124`).

## Consequências

**Positivas**
- O painel funciona com qualquer CSV que traga as colunas reconhecidas por
  `COLS` (`index.html:1218`), em PT ou EN.
- Não há risco de exibir número desatualizado embutido no build.

**Negativas / limites**
- O primeiro uso sempre exige uma importação. `Dados/drinks.csv` serve de
  amostra (`index.html`/`README.md`).
- Países fora da geografia entram como `Não classificado` e ficam fora do mapa
  (`index.html:1277`).

## Regra permanente

**Nunca hard-code valores do dataset.** Ao adicionar recurso que dependa dos
dados, ele deve derivar de `S.rows`/`filtered()`, nunca de constantes.

## Veja também
- [Modelo de dados](Referencia-Modelo-de-Dados)
- [Fluxo de dados](Arquitetura-Fluxo-de-Dados)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
