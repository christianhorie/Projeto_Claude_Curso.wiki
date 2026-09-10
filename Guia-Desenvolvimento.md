# Guia de desenvolvimento

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Como alterar o painel sem quebrar as invariantes do projeto. Leia também
`CLAUDE.md` na raiz, que é a fonte canônica das convenções.

## Onde mexer

- **Comportamento, dados, gráficos, chat, clima:** `Dashboards/index.html`, na
  seção numerada correspondente. Ver
  [Módulos do front-end](Referencia-Modulos-Frontend).
- **Rotas de proxy e segredos:** `server.js`.
- **Nunca** crie um `config.js` com chaves nem embuta chave no HTML. Novo
  serviço externo com segredo vira nova rota em `server.js`
  ([ADR-0002](ADR-0002-Proxy-Local-para-Segredos)).

## Navegação no arquivo grande

```bash
grep -nE "^\s+[0-9]+ ·" Dashboards/index.html   # lista as 19 seções
```

## Invariantes que não podem quebrar

| Invariante | Onde vive | Por quê |
| --- | --- | --- |
| Nenhum dado hard-coded além da geografia | `index.html:1056` | Requisito do cliente ([ADR-0004](ADR-0004-Sem-Dataset-Embutido)). |
| Estado só em `S`, nunca no DOM | `index.html:1093` | `renderAll` é o único re-render (`2070`). |
| `ingest` nunca lança | `index.html:1246` | Erros viram `problems`, não exceção. |
| Segredo nunca vai ao browser | `server.js:274` | `/api/config` só devolve booleanos. |
| Fonte de valor exibido não é só `rAF` | `index.html:1528` | `countUp` escreve o número final antes de animar. |

## Ao adicionar um filtro ou controle

1. Mute `S` e chame `renderAll()` (`index.html:2070`).
2. Inclua o novo controle no reset `#btnReset` (`index.html:2159`).
3. Ressincronize os `aria-pressed` no DOM.
4. Garanta que o filtro apareça em `aiContexto()` (`index.html:2480`) — senão o
   chat mente sobre o recorte.

## Ao mexer em cores

As cores puras do brand book são identidade; as **séries de dados** são uma
paleta derivada e validada (`index.html:1078`, `KCOLOR` em `1085`, `RAMP`/`DIV`
em `1088`). Antes de aceitar qualquer troca, rode o validador da skill
`dataviz`:

```bash
node scripts/validate_palette.js "<hex,…>" --mode light
```

O citron cru tem contraste 1,56:1 e **não** serve como cor de série (ver
`CLAUDE.md`). Ver [Padrões de código](Contribuicao-Padroes-de-Codigo).

## Convenções obrigatórias (resumo)

- Idioma pt-BR em UI, comentários e rótulos; números via `nf`/`nf0`.
- Um único tema claro — não adicionar dark mode por inversão.
- Acessibilidade já implementada e a manter: legenda sempre presente, tabela
  como alternativa textual, `aria-pressed`/`aria-sort`/`aria-expanded`,
  `prefers-reduced-motion`, foco visível, estilos de impressão.
- Estatística implementada à mão — mantê-la assim (`index.html:1111`).

## Inspecionar estado durante o desenvolvimento

O escopo do script inline expõe `S`, `filtered()` e `stats(...)` ao console do
browser. Para automatizar importação, copie o `index.html` para um harness
temporário que injete a chamada a `load()` com um `File` sintético dentro do
próprio `<script>` (pois `load` não está em `window`) e apague o harness ao
terminar (ver `CLAUDE.md`).

## Veja também
- [Padrões de código](Contribuicao-Padroes-de-Codigo)
- [Testes e validação](Guia-Testes-e-Validacao)
- [Fluxo de trabalho](Contribuicao-Fluxo-de-Trabalho)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
