# Troubleshooting

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## Importação de CSV

| Sintoma | Causa provável | Correção |
| --- | --- | --- |
| "Colunas não localizadas: …" | Cabeçalho não bate com os aliases de `COLS` | Renomeie as colunas ou some o alias em `index.html:1218`. |
| "Nenhuma linha numérica válida" | Valores não numéricos em todas as linhas | Verifique separador decimal; `toNum` aceita `,` e `.` (`index.html:1236`). |
| País some do mapa mas está na tabela | Sem correspondência em `GEO.index` | Esperado (`mapped:false`, `index.html:1282`); nome fora do Natural Earth. |
| "N linha(s) ignorada(s)" no console | Linhas incompletas ou duplicadas | Informativo; dedupe por `norm(nome)` (`index.html:1271`). |
| Acentos quebrados | Arquivo não é UTF-8 | `FileReader` lê como UTF-8 (`index.html:2135`); reexporte em UTF-8. |

## Chat com IA

| Sintoma | Causa | Correção |
| --- | --- | --- |
| Chat desligado, "servidor local desligado" | Aberto por `file://` | Rode `node server.js` e acesse por `http://localhost` (`index.html:2678`). |
| "GEMINI_API_KEY ausente no .env" | Chave vazia ou placeholder `COLE_` | Preencha `GEMINI_API_KEY` no `.env` e reinicie (`server.js:57`). |
| "Nenhum modelo Gemini respondeu" (502) | Toda a cadeia falhou | Veja `tentativas` na resposta; cheque cota/modelos em `GEMINI_MODELS` (`server.js:154`). |
| Falha imediata sem tentar outros modelos | Credencial inválida (400/401/403) | Não é reentrável — corrija a chave (`server.js:152`). |
| Resposta cortada ou vazia vira fallback | Corte por token ou filtro de segurança | Contexto grande; reduza a seleção (`server.js:147`). |

## Previsão do tempo

| Sintoma | Causa | Correção |
| --- | --- | --- |
| "OPENWEATHER_API_KEY ausente" (503) | Sem chave | Preencha no `.env` (`server.js:283`). |
| Erro 502 no clima | Chave OWM inválida (401 mascarado) | Verifique a chave; 401 vira 502 de propósito (`server.js:187`). |
| "Cidade não encontrada" (404) | Geocoding sem resultado | Cheque a grafia (`server.js:227`). |
| "Localização não autorizada" | Permissão de geolocalização negada | Busque por cidade no widget (`index.html:2454`). |

## Formulário de suporte

| Sintoma | Causa | Correção |
| --- | --- | --- |
| "Sem permissão para registrar" (401/403) | RLS ou chave incorreta | Cheque a policy `insert` e a publishable key (`index.html:2299`). |
| "Sem conexão com o servidor de dados" | Rede/CORS | `fetch` rejeitou (`TypeError`) — cheque internet (`index.html:2308`). |
| Erro de validação em pt-BR antes da rede | CHECK espelhado no cliente | Ajuste os campos ao limite (`index.html:2258`). |

## Servidor

| Sintoma | Causa | Correção |
| --- | --- | --- |
| `fetch is not defined` / erro no boot | Node < 18 | Atualize para Node 18+ (`server.js:91`). |
| 403 "Acesso negado" em um arquivo | Path traversal barrado | O arquivo está fora de `Dashboards/` (`server.js:248`). |
| Porta ocupada | Outra instância na 4173 | Ajuste `PORT` no `.env` (`server.js:47`). |

## Veja também
- [Primeiros passos](Guia-Primeiros-Passos)
- [API HTTP](Referencia-API-HTTP)
- [Integrações externas](Arquitetura-Integracoes-Externas)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
