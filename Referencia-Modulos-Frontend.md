# Módulos do front-end

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Referência das funções e objetos do `<script>` principal de
`Dashboards/index.html`, agrupados pelas seções numeradas. Todos vivem no escopo
do script inline (não em `window`), exceto `window.NITRO_GEO` e
`window.__redrawPicker` (`index.html:1487`).

## Utilitários (`index.html:1066`)

| Símbolo | Assinatura | Papel |
| --- | --- | --- |
| `$` / `$$` | `(sel) => Element` / `Element[]` | `querySelector` / `querySelectorAll`. |
| `el` | `(tag, attrs, html) => Element` | Cria elemento com atributos e innerHTML. |
| `esc` | `(s) => string` | Escapa `& < > " '` para HTML. |
| `nf` / `nf0` | `(v, dec=1)` | Número pt-BR com/sem casas decimais. |
| `clamp` | `(v, a, b)` | Limita ao intervalo. |
| `norm` | `(s) => string` | Minúsculas, sem acento, só `[a-z]` — chave de match. |

## Estatística — seção 1 (`index.html:1111`)

| Função | Retorno | Nota |
| --- | --- | --- |
| `stats(values)` | `{n, sum, mean, median, min, max, sd, variance, q1, q3, iqr, range, cv, skew, sorted}` | Desvio **amostral** (n−1) (`1127`); assimetria só com n>2 (`1130`). |
| `quantile(sorted, p)` | número | Interpolação linear (`1115`). |
| `pearson(xs, ys)` | `{r, n, slope, intercept, p}` | Requer n≥3; inclui p-valor (`1138`). |
| `pValue(r, n)` | número | p bicaudal via t + beta incompleta (`1181`). |
| `betacf`/`gammaln`/`betai` | — | Núcleo da beta incompleta (`1149`+). |
| `pTxt(p)` / `strength(r)` | string | Formatação textual do p e da força de correlação (`1187`). |

## Importação — seção 2 (`index.html:1191`)

| Função | Papel |
| --- | --- |
| `sniffDelim(head)` | Detecta `, ; \t \|` pelo maior número de campos (`1193`). |
| `parseCSV(text, delim)` | Máquina de estados com aspas e `""` (`1202`). |
| `COLS` | Dicionário de aliases PT/EN por campo (`1218`). |
| `mapHeader(headers)` | Índice de coluna por campo; exato → substring (`1225`). |
| `toNum(v)` | Decimal pt-BR e en → number ou NaN (`1236`). |
| `ingest(text, fileName)` | Orquestra tudo; nunca lança; devolve `{rows, problems, file}` (`1246`). |

## Geometria — seção 3 (`index.html:1293`)

| Símbolo | Papel |
| --- | --- |
| `ARCS` | Arcos delta-decodificados do TopoJSON (`1295`). |
| `ring(idxs)` | Reconstrói anel a partir de índices de arco (`1303`). |
| `EE(lon, lat)` | Projeção Equal Earth (`1316`). |
| `FIT` / `proj` | Enquadramento no viewBox 1000×476 (`1329`, `1339`). |
| `GEOPATH` | Paths SVG por país; quebra antimeridiano (`1341`). |
| `SKIP_GEO` | Ids excluídos (Antártica, `'10'`) (`1327`). |
| `PTXY` | Centroides projetados dos micro-Estados (`1369`). |

## Seleção e controles — seções 4 e 6

| Função | Papel |
| --- | --- |
| `filtered()` | Aplica continente + país + faixa (`1376`). |
| `recomputeDomain()` | Refaz `domain`/`range` na troca de métrica (`1384`). |
| `buildControls()` | Monta seg. de métrica, chips de continente, picker, range (`1420`). |
| `buildPicker()` | Popover de seleção de países com busca (`1457`). |
| `syncRange()` | Slider duplo (400 passos) ↔ valores da métrica (`1495`). |

## Render — seções 7 a 15

| Função | Alvo (com a linha em `index.html`) |
| --- | --- |
| `renderKPIs(rows, st)` | Cartões de KPI + hero (`1539`). |
| `countUp(node, to, dec)` | Anima número; escreve o final primeiro (`1526`). |
| `drawHeroSpark(st)` | Sparkline do hero (`1567`). |
| `renderMap(rows)` / `zoomAt` | Mapa coroplético + zoom/pan (`1597`, `1673`). |
| `renderCorr(rows)` / `renderScatter` | Correlação e dispersão (`1693`, `1761`). |
| `renderRank(rows)` | Ranking ordenável (`1835`). |
| `renderMix(rows)` | Barras empilhadas por continente (`1874`). |
| `renderDist(rows, st)` | Histograma da distribuição (`1937`). |
| `renderTable(rows)` | Tabela com busca e ordenação (`1996`). |
| `renderInsights(rows, st)` | Frases-resumo automáticas (`2033`). |
| `renderAll()` | Orquestrador único, em `rAF` (`2070`). |

## Boot e eventos — seção 16 (`index.html:2096`)

| Símbolo | Papel |
| --- | --- |
| `load(file)` | `FileReader` → `ingest` → popula `S`, revela a UI (`2103`). |
| `showError(list)` | Painel de erro de importação (`2098`). |
| `exportCSV()` | Exporta a seleção ativa (`2184`). |
| bloco de suporte | IIFE do modal + `POST` ao Supabase (`2231`). |
| `SUPABASE` | `{url, key(publishable), tabela}` (`2225`). |

## Serviços externos — seções 17 a 19

| Símbolo | Papel |
| --- | --- |
| `API_ON` | `true` só sob `http:`/`https:` (`2325`). |
| `CAPS` | Flags vindas de `/api/config` (`2326`). |
| `api(path, opts)` | Wrapper de `fetch` para `/api/*` (`2328`). |
| `WX` | Módulo de clima (IIFE) com `iniciar()` (`2364`). |
| `aiContexto()` | Serializa a seleção ativa para o chat (`2480`). |
| `AI` | Módulo de chat (IIFE) com `abrir`, `aberto`, `sincronizar` (`2533`). |

## Atalhos de teclado (`index.html:2694`)

| Tecla | Ação |
| --- | --- |
| `O` | Importar planilha. |
| `1`–`4` | Métrica: álcool puro / cerveja / destilados / vinho. |
| `R` | Redefinir filtros. |
| `G` | Abrir o chat com os dados. |

## Veja também
- [Componentes](Arquitetura-Componentes)
- [Fluxo de dados](Arquitetura-Fluxo-de-Dados)
- [Modelo de dados](Referencia-Modelo-de-Dados)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
