# ADR-0001 — Produto como arquivo único estático

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

- **Status:** Aceito
- **Data:** anterior a esta documentação (registrado retroativamente)

## Contexto

O entregável precisa ser fácil de distribuir e abrir sem infraestrutura: um
analista deve conseguir dar duplo clique e usar. Não há equipe de front-end
dedicada a manter uma cadeia de build.

## Decisão

Todo o produto vive em **um único arquivo** `Dashboards/index.html`
(~2.700 linhas), com CSS e JS inline e **zero dependências de runtime
JavaScript** — sem npm, bundler ou biblioteca de charting. Os gráficos são SVG
montado à mão (`renderMap`, `renderScatter`, etc., em `index.html:1584`+). A
estatística é implementada à mão (`index.html:1111`): desvio amostral (n−1),
quantis por interpolação, Pearson e p-valor via beta incompleta.

## Consequências

**Positivas**
- Abre por `file://` sem servidor (`index.html:2325`).
- Nenhuma superfície de supply-chain de dependências.
- Versionamento trivial: um diff, um arquivo.

**Negativas / limites**
- O arquivo é grande; a navegação depende dos cabeçalhos de seção `N · TÍTULO`.
- Não há tree-shaking nem lazy-load; tudo carrega de uma vez.
- A fonte Poppins ainda vem de um CDN (`index.html:9`) — a única exceção ao
  "sem CDN". Há fallback de fonte do sistema se o CDN falhar.

## Alternativas consideradas

- **SPA com framework + build:** rejeitada por adicionar toolchain e quebrar o
  requisito de abrir por `file://`.
- **Biblioteca de charting (D3/Chart.js):** rejeitada; manteria dependência de
  runtime e CDN.

## Veja também
- [Visão geral](Arquitetura-Visao-Geral)
- [ADR-0002 — Proxy local para segredos](ADR-0002-Proxy-Local-para-Segredos)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
