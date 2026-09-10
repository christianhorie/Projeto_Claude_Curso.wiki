# Componentes

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## `Dashboards/index.html`

Ordem física do arquivo (`index.html:1` → `index.html:2707`):

1. `<head>` com `<meta>`, `<title>` e o `<link>` da fonte Poppins
   (`index.html:1`–`index.html:9`).
2. `<style>` — tokens de tema, app bar, layout, empty state, filtros, KPIs,
   chrome dos gráficos, footer, FAB/modal (`index.html:10`–`index.html:661`).
3. Markup (`index.html:662`–`index.html:1055`), incluindo o FAB e o modal de
   suporte (`index.html:954`).
4. `<script>window.NITRO_GEO={…}</script>` — payload geográfico TopoJSON em uma
   única linha (`index.html:1056`).
5. `<script>` principal, dividido em **19 seções numeradas por comentário**
   (`index.html:1058`–`index.html:2705`).

### Seções do script principal

| Seção | Linha | Responsabilidade |
| --- | --- | --- |
| utils / state | `1066` / `1092` | Helpers (`$`, `nf`, `norm`, `esc`, `clamp`) e o objeto de estado `S`. |
| 1 · Estatística | `1111` | `stats`, `quantile`, `pearson`, `pValue` e a cadeia beta incompleta. |
| 2 · Importação do CSV | `1191` | `sniffDelim`, `parseCSV`, `mapHeader`, `toNum`, `ingest`. |
| 3 · Geometria / Projeção | `1293` | Equal Earth (`EE`), `GEOPATH`, `FIT`, quebra de antimeridiano. |
| 4 · Seleção / Filtros | `1372` | `filtered()`, `recomputeDomain()`. |
| 5 · Tooltip | `1391` | `tipShow` / posicionamento do tooltip flutuante. |
| 6 · Controles | `1418` | `buildControls`, `buildPicker`, `syncRange`. |
| 7 · KPIs | `1523` | `renderKPIs`, `countUp`, `drawHeroSpark`. |
| 8 · Mapa coroplético | `1584` | `renderMap`, `zoomAt`. |
| 9 · Correlação | `1684` | `renderCorr`, `renderScatter`. |
| 10 · Ranking | `1833` | `renderRank`. |
| 11 · Perfil por continente | `1872` | `renderMix` (barras empilhadas). |
| 12 · Distribuição | `1935` | `renderDist` (histograma). |
| 13 · Tabela | `1984` | `renderTable`. |
| 14 · Insights | `2031` | `renderInsights`. |
| 15 · Render principal | `2067` | `renderAll()` — orquestra tudo via `requestAnimationFrame`. |
| 16 · Boot / Eventos | `2096` | `load()`, drag & drop, reset, export, nav, resize; e o bloco de suporte Supabase (`2211`). |
| 17 · Serviços externos | `2319` | `api()`, `API_ON`, `CAPS`. |
| 18 · Clima | `2337` | Módulo `WX` (OpenWeatherMap). |
| 19 · Chat com IA | `2472` | `aiContexto()`, módulo `AI` (Gemini) e boot dos recursos. |

> **Como navegar rápido.** Cada cabeçalho segue o padrão `N · TÍTULO`. Use
> `grep -nE "^\s+[0-9]+ ·" Dashboards/index.html` para listar todas as seções.

### Diagrama de dependência interna

```mermaid
flowchart TD
  load[load / ingest §2] --> S[(estado S)]
  controls[buildControls §6] --> S
  S --> filtered[filtered §4]
  filtered --> renderAll[renderAll §15]
  renderAll --> KPIs[renderKPIs §7]
  renderAll --> Map[renderMap §8]
  renderAll --> Corr[renderCorr §9]
  renderAll --> Rank[renderRank §10]
  renderAll --> Mix[renderMix §11]
  renderAll --> Dist[renderDist §12]
  renderAll --> Table[renderTable §13]
  renderAll --> Insights[renderInsights §14]
  renderAll --> AIsync[AI.sincronizar §19]
  stats[stats/pearson §1] --> renderAll
  GEO[NITRO_GEO §3] --> Map
```

`renderAll()` (`index.html:2070`) é o ponto único de re-render: recalcula
`filtered()`, monta as estatísticas e chama cada `render*`. Toda interação de UI
muta `S` e chama `renderAll()` — **não há estado guardado no DOM**.

## `server.js`

Node puro, zero dependências, ~324 linhas. Estrutura em 6 blocos numerados:

| Bloco | Linha | Responsabilidade |
| --- | --- | --- |
| 1 · Leitor de `.env` | `28` | `loadEnv()` — parser mínimo linha a linha, sem dependência. |
| 2 · Utilidades HTTP | `62` | `sendJSON`, `readBody` (limite 256 KB), `callJSON` (fetch com timeout), `safeUpstreamMessage`. |
| 3 · Gemini | `114` | `geminiGenerate` com cadeia de fallback; `SYSTEM_PROMPT`. |
| 4 · OpenWeatherMap | `176` | `weatherByCoords`, `geocode`. |
| 5 · Arquivos estáticos | `236` | `serveStatic` com barreira de path traversal. |
| 6 · Roteamento | `268` | `http.createServer` com as rotas `/api/*` e o fallback estático. |

> **Atenção à numeração.** `CLAUDE.md` fala de um "§5" que gravaria o suporte
> via `POST /api/suporte`. Essa rota **não existe** em `server.js` — o bloco 5
> é o servidor de estáticos. Ver
> [Integrações externas](Arquitetura-Integracoes-Externas#suporte-supabase).

### Segurança embutida no proxy

- **Chave nunca sai:** `/api/config` devolve só booleanos (`index.html`
  consome em `CAPS`), nunca a chave (`server.js:274`, `server.js:56`).
- **Path traversal:** `serveStatic` resolve o caminho e recusa qualquer coisa
  fora de `Dashboards/` (`server.js:248`).
- **Eco de chave no upstream:** `safeUpstreamMessage` mascara `key=`/`token=`
  antes de repassar erro (`server.js:106`).
- **Bind local:** o servidor escuta em `127.0.0.1` (`server.js:319`).

## Veja também
- [Fluxo de dados](Arquitetura-Fluxo-de-Dados)
- [Módulos do front-end](Referencia-Modulos-Frontend)
- [API HTTP](Referencia-API-HTTP)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
