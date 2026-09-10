# Modelo de dados

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## CSV de entrada

O painel aceita CSV com delimitador `, ; \t |` (auto-detectado). As colunas são
reconhecidas por aliases PT/EN em `COLS` (`index.html:1218`); a ordem não
importa. Campos reconhecidos:

| Campo interno | Aliases (amostra) | Obrigatório |
| --- | --- | --- |
| `country` | `country`, `pais`, `nome`, `name` | Sim |
| `beer` | `beer_servings`, `cerveja` | Sim |
| `spirit` | `spirit_servings`, `destilados`, `licor` | Sim |
| `wine` | `wine_servings`, `vinho` | Sim |
| `total` | `total_litres_of_pure_alcohol`, `alcool_puro` | Sim |

Se qualquer campo não for localizado, `ingest` recusa o arquivo e mostra o
cabeçalho lido (`index.html:1255`). Exemplo mínimo (`Dados/drinks.csv`):

```csv
country,beer_servings,spirit_servings,wine_servings,total_litres_of_pure_alcohol
Afghanistan,0,0,0,0.0
Albania,89,132,54,4.9
```

`drinks.csv` traz 193 países e é a amostra de teste read-only.

## Linha normalizada (em memória)

`ingest` produz objetos com esta forma (`index.html:1275`):

| Chave | Origem | Exemplo |
| --- | --- | --- |
| `country` | nome do CSV | `"Italy"` |
| `id` | `GEO.index[norm(nome)]` | id ISO-3166 numérico ou `null` |
| `cont` | `GEO.meta[id].r` | `"Europa"` ou `"Não classificado"` |
| `sub` | `GEO.meta[id].s` | `"Southern Europe"` |
| `iso` | `GEO.meta[id].a` | `"ITA"` |
| `beer`/`spirit`/`wine`/`total` | `toNum` | numéricos |
| `servings` | `beer+spirit+wine` | soma de doses |
| `mapped` | tem polígono ou centroide? | boolean |

## `window.NITRO_GEO` (payload geográfico)

Definido em `index.html:1056` — TopoJSON Natural Earth 1:110M em uma linha.

```mermaid
erDiagram
  NITRO_GEO ||--o{ arcs : contém
  NITRO_GEO ||--o{ geometries : contém
  NITRO_GEO ||--|| transform : "scale/translate"
  NITRO_GEO ||--o{ meta : "id -> {n,a,r,s}"
  NITRO_GEO ||--o{ index : "norm(nome) -> id"
  NITRO_GEO ||--o{ pts : "id -> [lon,lat]"
```

| Chave | Conteúdo |
| --- | --- |
| `transform` | `{scale, translate}` do delta-encoding (`index.html:1296`). |
| `arcs` | Arcos delta-encoded, decodificados em `ARCS`. |
| `geometries` | Polígonos por país (`t`=tipo, `a`=arcos, `i`=id). |
| `meta[id]` | `{n:nome, a:ISO3, r:continente, s:sub-região}`. |
| `index[norm(nome)]` | Chave de join nome → id. |
| `pts[id]` | Centroides `[lon,lat]` dos 29 micro-Estados sem polígono nessa escala. |

Projeção **Equal Earth** (`EE`, `index.html:1316`), enquadrada por `FIT`,
Antártica excluída via `SKIP_GEO` (`index.html:1327`). Rings que cruzam o
antimeridiano (Rússia, Fiji) são quebrados em sub-caminhos em `GEOPATH`
(`index.html:1350`) — remover isso reintroduz faixas horizontais no mapa.

## CSV de exportação {#csv-de-exportação}

`exportCSV()` (`index.html:2184`) grava a seleção ativa com cabeçalho canônico
de 9 colunas (`index.html:2186`), BOM UTF-8 e CRLF:

```csv
country,iso3,continent,subregion,beer_servings,spirit_servings,wine_servings,total_servings,total_litres_of_pure_alcohol
```

Nome do arquivo: `nitro_consumo_alcool_selecao_<YYYY-MM-DD>.csv`. Exemplo real
em `Dados/nitro_consumo_alcool_selecao_2026-09-08.csv`. Note que o export tem
**mais** colunas que a entrada mínima (inclui `iso3`, `continent`, `subregion`,
`total_servings` derivados do join).

## Métricas (`index.html:1078`)

| Métrica | `unit` | `dec` | `hex` |
| --- | --- | --- | --- |
| `total` (Álcool puro) | L/hab/ano | 1 | `#003663` |
| `beer` (Cerveja) | doses/hab/ano | 0 | `#8A9B00` |
| `spirit` (Destilados) | doses/hab/ano | 0 | `#0075BF` |
| `wine` (Vinho) | doses/hab/ano | 0 | `#A62C5B` |

## Tabela `suporte_mensagens` (Supabase)

| Coluna | Preenchida por | CHECK espelhado no cliente |
| --- | --- | --- |
| `nome` | cliente | ≤ 120 chars (`index.html:2259`) |
| `email` | cliente | regex + ≤ 254 (`index.html:2260`) |
| `assunto` | cliente | `duvida\|erro\|sugestao\|outro` (`index.html:2261`) |
| `mensagem` | cliente | ≤ 4000 (`index.html:2262`) |
| `id` | banco | fora do privilégio `anon` |
| `enviado_em` | banco (`default now()`) | fora do privilégio `anon` |

## Veja também
- [Fluxo de dados](Arquitetura-Fluxo-de-Dados)
- [Módulos do front-end](Referencia-Modulos-Frontend)
- [ADR-0004 — Sem dataset embutido](ADR-0004-Sem-Dataset-Embutido)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
