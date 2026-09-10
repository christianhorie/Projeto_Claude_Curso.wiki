# Padrões de código

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Fonte canônica: `CLAUDE.md` na raiz. Este documento resume e ancora no código.

## Idioma

Toda a UI, comentários e rótulos em **português (pt-BR)**. Números sempre por
`nf()`/`nf0()` com `toLocaleString('pt-BR')` (`index.html:1071`) — vírgula
decimal, ponto de milhar, com unidade.

## Cores e paleta

| Grupo | Constante | Fonte |
| --- | --- | --- |
| Métricas (séries de bebida) | `METRICS[*].hex` | `index.html:1078` |
| Continentes | `KCOLOR` | `index.html:1085` |
| Rampa sequencial | `RAMP` | `index.html:1088` |
| Divergente | `DIV` | `index.html:1089` |

As cores puras do brand book (Admiral `#003663`, Citron `#B9DA00`, Chartreuse
`#94C356`, Gunmetal `#424242`) são identidade; as séries de dados são uma
paleta **derivada e validada**. Antes de aceitar troca de cor, rode o validador
da skill `dataviz` (`node scripts/validate_palette.js "<hex,…>" --mode light`).
O citron cru (contraste 1,56:1) não serve como cor de série.

Componentes seguem a skill `nitro-padrao-sistemas`: raio `.75rem`, cards
brancos, fundo `#F4F4F6`, tipografia Poppins.

## Tema

Um único tema claro, deliberado. **Não** adicionar dark mode por inversão —
exigiria novos passos de paleta validados contra a superfície escura.

## Acessibilidade (manter)

- Legenda sempre presente; tabela como alternativa textual.
- `aria-pressed`/`aria-sort`/`aria-expanded` sincronizados com `S`.
- `prefers-reduced-motion` respeitado (`index.html:1527`).
- Foco visível em citron; estilos de impressão.
- Animações `rAF` nunca são a única fonte de um valor — `countUp` escreve o
  número final antes de animar (`index.html:1528`).

## Estilo de JS

- `'use strict'` no topo de ambos os scripts (`index.html:1059`, `server.js:1`).
- Funções de render são **puras**: recebem `rows`, escrevem `innerHTML`.
- Escapar toda saída de texto com `esc()` antes de injetar HTML.
- Estatística implementada à mão — não trazer biblioteca (`index.html:1111`).
- Sem dependências de runtime; sem `config.js` com chaves.

## Estatística — regras numéricas

- Desvio padrão **amostral** (n−1) (`index.html:1127`).
- Mediana/quartis por interpolação linear (`index.html:1115`).
- Correlação de Pearson + p-valor bicaudal via beta incompleta
  (`index.html:1146`).
- "Correlação não é causalidade" — refletido no `SYSTEM_PROMPT`
  (`server.js:170`).

## Veja também
- [Desenvolvimento](Guia-Desenvolvimento)
- [Fluxo de trabalho](Contribuicao-Fluxo-de-Trabalho)
- [Módulos do front-end](Referencia-Modulos-Frontend)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
