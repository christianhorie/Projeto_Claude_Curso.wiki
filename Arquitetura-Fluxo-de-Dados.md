# Fluxo de dados

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Ponta a ponta: um CSV vira linhas normalizadas, alimenta o estado `S`, é
filtrado por `filtered()`, renderizado por funções puras e pode ser exportado
de volta em CSV. Nada disso toca a rede — exceto o chat, que serializa a
seleção ativa.

## Pipeline completo

```mermaid
flowchart TD
  file[Arquivo CSV] -->|FileReader| load[load §16 :2103]
  load --> ingest[ingest §2 :1246]
  ingest --> sniff[sniffDelim :1193]
  sniff --> parse[parseCSV :1202]
  parse --> mapH[mapHeader :1225]
  mapH --> toNum[toNum :1236]
  toNum --> dedupe[dedupe por norm nome]
  dedupe --> join[join geográfico GEO.index :1273]
  join --> rows["{rows, problems, file}"]
  rows --> S[(estado S :1093)]
  S --> filtered[filtered §4 :1376]
  filtered --> render[renderAll §15 :2070]
  filtered --> export[exportCSV :2184]
  filtered --> ai[aiContexto §19 :2480]
```

## 1. Importação (§2)

`load(file)` (`index.html:2103`) abre um `FileReader` e chama `ingest(text,
fileName)` (`index.html:2246`). `ingest` **nunca lança**: devolve
`{rows, problems, file}` em caso de sucesso ou `{problems}` em caso de falha
(`index.html:1251`, `index.html:1285`).

Etapas dentro de `ingest`:

| Passo | Função | Detalhe | Fonte |
| --- | --- | --- | --- |
| Remove BOM | — | `text.replace(/^﻿/, '')` | `1248` |
| Detecta delimitador | `sniffDelim` | Testa `, ; \t \|`, escolhe o de maior contagem | `1193` |
| Faz o parse | `parseCSV` | Máquina de estados que respeita aspas e `""` escapado | `1202` |
| Mapeia colunas | `mapHeader` | Aliases PT/EN em `COLS`; match exato e depois por substring | `1225` |
| Converte números | `toNum` | Decimal pt-BR (`,`) e en (`.`); milhar removido | `1236` |
| Deduplica | `Set(norm(name))` | Primeira ocorrência vence | `1270` |

Linhas sem nome, com número não finito, ou duplicadas são contadas em `skipped`
e viram um aviso em `problems` (`index.html:1286`). Se nada válido sobrar,
retorna `{problems:['Nenhuma linha numérica válida foi encontrada.']}`
(`index.html:1285`).

## 2. Join geográfico

Para cada linha, `ingest` resolve o país contra a geografia:

```
GEO.index[norm(nome)] -> id ISO-3166 -> GEO.meta[id] = {n, a(ISO3), r(continente), s(sub-região)}
```

(`index.html:1273`–`index.html:1283`). Países sem correspondência recebem
`cont:'Não classificado'`, `mapped:false` e ficam **fora do mapa**, mas
**presentes** nas estatísticas e na tabela — degradação intencional
(`index.html:1277`, `index.html:1288`). O flag `mapped` também exige que o país
tenha polígono (`GEOPATH[id]`) ou centroide (`GEO.pts[id]`) (`index.html:1282`).

## 3. Estado (objeto `S`)

Estado único, sem framework (`index.html:1093`):

| Campo | Tipo | Papel |
| --- | --- | --- |
| `rows` | array | Todas as linhas válidas do CSV. |
| `metric` | string | Métrica ativa: `total`/`beer`/`spirit`/`wine`. |
| `conts` | `Set` | Continentes ativos. |
| `countries` | `Set` | Países fixados (vazio = todos). |
| `range` / `domain` | `[min,max]` | Faixa selecionada / faixa possível da métrica. |
| `mapClass` | string | Classificação do mapa (`quantile`, …). |
| `rankOrder` | string | `desc`/`asc` no ranking. |
| `sx` / `sy` | string | Par de eixos do scatter. |
| `hiddenK` | `Set` | Continentes ocultos na dispersão. |
| `sort` | `{k,d}` | Coluna e direção da tabela. |
| `q` | string | Busca da tabela. |
| `zoom` | `{k,x,y}` | Zoom/pan do mapa. |

## 4. Seleção (§4)

`filtered()` (`index.html:1376`) aplica três predicados: continente ∈ `conts`,
país ∈ `countries` (ou `countries` vazio), e valor da métrica dentro de
`range` (com folga de `1e-9`). `recomputeDomain()` (`index.html:1384`) refaz
`domain`/`range` quando a métrica muda.

## 5. Render (§7–§14)

`renderAll()` (`index.html:2070`) roda dentro de um `requestAnimationFrame`,
computa `rows = filtered()` e `st = stats(...)` uma vez, e delega a cada
`render*`. Cada função é **pura**: recebe `rows` e escreve `innerHTML` de SVG/
HTML — sem biblioteca de charting. Se `rows` está vazio, mostra um aviso e não
renderiza KPIs (`index.html:2078`).

## 6. Export

`exportCSV()` (`index.html:2184`) serializa **a seleção ativa** (`filtered()`)
com o cabeçalho canônico de 9 colunas, adiciona BOM, e dispara download com
nome `nitro_consumo_alcool_selecao_<YYYY-MM-DD>.csv`. Ver o schema em
[Modelo de dados](Referencia-Modelo-de-Dados#csv-de-exportação).

## 7. Contexto do chat

`aiContexto()` (`index.html:2480`) serializa `filtered()` — estatísticas,
correlações e a tabela (ou as pontas do ranking acima de 250 países) — em texto.
É a **única** coisa que o Gemini enxerga: o chat respeita os filtros por
construção, não por instrução no prompt. Ver
[Integrações externas](Arquitetura-Integracoes-Externas#chat-gemini).

## Veja também
- [Componentes](Arquitetura-Componentes)
- [Modelo de dados](Referencia-Modelo-de-Dados)
- [Módulos do front-end](Referencia-Modulos-Frontend)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
