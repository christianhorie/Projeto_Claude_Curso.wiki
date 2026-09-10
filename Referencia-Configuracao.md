# Configuração

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

A configuração vive no `.env` na raiz do projeto, lido por `server.js` na
inicialização (`server.js:45`). O `.env` **não é versionado**
(`.gitignore` cobre `.env*` exceto `.env.example`). Copie o modelo:

```bash
cp .env.example .env
```

## Variáveis de ambiente

| Variável | Obrigatória | Padrão | Propósito | Fonte |
| --- | --- | --- | --- | --- |
| `GEMINI_API_KEY` | para o chat | vazio | Chave do Google Gemini. | `server.js:48` |
| `GEMINI_MODELS` | não | `gemini-3.6-flash,gemini-3.5-flash-lite,gemini-flash-latest,gemini-3.6-pro` | Cadeia de fallback, em ordem de preferência. | `server.js:53` |
| `OPENWEATHER_API_KEY` | para o clima | vazio | Chave do OpenWeatherMap. | `server.js:49` |
| `PORT` | não | `4173` | Porta do servidor local. | `server.js:47` |

> **Nunca** cole valores reais deste arquivo em documentação, chat, e-mail ou
> ticket. Documente sempre o **nome** e o propósito. Modelo de valores:
> `GEMINI_API_KEY=<preencher>`.

## Como as flags derivam das chaves

`server.js` reduz cada chave a um booleano antes de expô-la ao front-end
(`server.js:57`):

```js
HAS_GEMINI = GEMINI_KEY.length > 0 && !/^COLE_/i.test(GEMINI_KEY)
HAS_OWM    = OWM_KEY.length   > 0 && !/^COLE_/i.test(OWM_KEY)
```

Ou seja, uma chave vazia **ou** um placeholder que comece com `COLE_` deixa o
recurso desligado. `/api/config` devolve `{gemini, clima, modelos}` — jamais a
chave (`server.js:274`). Ver [API HTTP](Referencia-API-HTTP#get-apiconfig).

## Leitor de `.env` (parser mínimo)

`loadEnv` (`server.js:28`) faz um parse linha a linha, sem dependência:

- Ignora linhas em branco e as que começam com `#` (`server.js:33`).
- Divide na **primeira** `=` (`server.js:35`).
- Remove aspas simples/duplas ao redor do valor (`server.js:39`).
- `process.env` tem precedência sobre o arquivo (`server.js:45`).

## Configuração do cliente (não é `.env`)

O `index.html` tem uma constante embutida que **não** é segredo:

| Constante | Valor | Natureza |
| --- | --- | --- |
| `SUPABASE.url` | endpoint do projeto Supabase | público |
| `SUPABASE.key` | `sb_publishable_…` (mascarada nos docs) | publishable, feita para o front-end |
| `SUPABASE.tabela` | `suporte_mensagens` | público |

(`index.html:2225`). A chave secreta (`sb_secret_…`) **nunca** entra no HTML —
ver [Segurança](Operacao-Seguranca#achado--chave-supabase-publishable-exposta).

## Arquivos correlatos no repositório

| Arquivo | Papel |
| --- | --- |
| `.env` | Valores reais (não versionado). |
| `.env.example` | Modelo com nomes e comentários. |
| `.env - Copia.example` | Cópia antiga do modelo (candidata a remoção — ver backlog). |

## Veja também
- [API HTTP](Referencia-API-HTTP)
- [Execução e deploy](Operacao-Execucao-e-Deploy)
- [Segurança](Operacao-Seguranca)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
