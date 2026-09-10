# Referência da API HTTP

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Todas as rotas são servidas por `server.js` em `http://localhost:4173` (porta
configurável por `PORT`). Roteamento em `server.js:269`. Qualquer caminho fora
de `/api/*` cai no servidor de estáticos (`server.js:313`); um `/api/*`
desconhecido devolve `404 {erro:'Rota inexistente.'}` (`server.js:312`).

Headers comuns das respostas JSON (`server.js:65`): `content-type:
application/json; charset=utf-8`, `cache-control: no-store`,
`x-content-type-options: nosniff`.

## `GET /api/config`

Informa quais recursos o servidor tem configurados. **Nunca** devolve chaves.

**Resposta 200** (`server.js:274`):

| Campo | Tipo | Significado |
| --- | --- | --- |
| `gemini` | boolean | `true` se `GEMINI_API_KEY` presente e não é placeholder. |
| `clima` | boolean | `true` se `OPENWEATHER_API_KEY` presente e não é placeholder. |
| `modelos` | string[] | Lista de modelos Gemini se `gemini`; senão `[]`. |

Os booleanos derivam de `HAS_GEMINI`/`HAS_OWM`, que exigem chave não vazia e
que não comece com `COLE_` (`server.js:57`).

## `GET /api/weather`

Tempo atual + previsão. Requer `OPENWEATHER_API_KEY`.

**Parâmetros de query** (`server.js:283`):

| Param | Obrigatório | Descrição |
| --- | --- | --- |
| `cidade` | opcional | Nome da cidade; geocodificado antes da busca (`server.js:286`). |
| `lat`, `lon` | opcional | Coordenadas; usadas se `cidade` ausente. |

Regra: se `cidade` vier, resolve `lat`/`lon` por geocoding; senão exige
`lat`+`lon` numéricos.

**Resposta 200** — objeto pt-BR (`server.js:192`): `local {nome, pais, lat,
lon}`, `fuso` (segundos), `atual {temp, sensacao, min, max, umidade, pressao,
visibilidade, nuvens, ventoVel, ventoDir, ventoRajada, descricao, icone, grupo,
nascer, por, momento}`, `previsao[]` (até 8 pontos: `momento, temp, chuva%,
icone, descricao`).

**Erros**:

| Status | Corpo | Causa |
| --- | --- | --- |
| 503 | `{erro:'OPENWEATHER_API_KEY ausente no .env.'}` | Sem chave (`server.js:283`). |
| 400 | `{erro:'Informe lat e lon, ou cidade.'}` | Coordenadas não finitas (`server.js:288`). |
| 404 | `{erro:'Cidade não encontrada.'}` | Geocoding sem resultado (`server.js:227`). |
| 502 | `{erro:<msg upstream mascarada>}` | 401 do OWM é convertido em 502 (`server.js:187`). |

## `POST /api/chat`

Pergunta ao Gemini sobre a seleção ativa. Requer `GEMINI_API_KEY`.

**Corpo** (JSON):

| Campo | Tipo | Limite | Fonte |
| --- | --- | --- | --- |
| `pergunta` | string | fatiada em 2000 chars | `server.js:300` |
| `contexto` | string | fatiada em 60000 chars | `server.js:301` |

Corpo total ≤ 256 KB (`server.js:63`), senão a conexão é destruída.

**Resposta 200** (`server.js:306`):

| Campo | Tipo | Significado |
| --- | --- | --- |
| `resposta` | string | Texto gerado. |
| `modelo` | string | Modelo que respondeu. |
| `tentativas` | array | Modelos que falharam antes (vazio se o primeiro respondeu). |

**Erros**:

| Status | Corpo | Causa |
| --- | --- | --- |
| 405 | `{erro:'Use POST.'}` | Método diferente de POST (`server.js:294`). |
| 503 | `{erro:'GEMINI_API_KEY ausente no .env.'}` | Sem chave (`server.js:295`). |
| 400 | `{erro:'JSON inválido ou grande demais.'}` | Parse falhou (`server.js:298`). |
| 400 | `{erro:'Pergunta vazia.'}` | `pergunta` vazia (`server.js:302`). |
| 502 | `{erro, tentativas}` | Nenhum modelo respondeu (`server.js:308`). |

## Estáticos `GET /*`

`serveStatic` (`server.js:244`) mapeia `/` → `index.html` e serve qualquer
arquivo dentro de `Dashboards/`. MIME por extensão (`server.js:237`).

| Status | Causa |
| --- | --- |
| 200 | Arquivo encontrado (`cache-control: no-cache`, `nosniff`). |
| 403 | Path traversal — caminho fora de `Dashboards/` (`server.js:248`). |
| 404 | Arquivo inexistente (`server.js:254`). |

## Fallback de erro

Qualquer exceção não tratada no handler vira `{erro}` com status `e.status ||
500` (`server.js:315`).

## Veja também
- [Integrações externas](Arquitetura-Integracoes-Externas)
- [Configuração](Referencia-Configuracao)
- [Componentes](Arquitetura-Componentes)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
