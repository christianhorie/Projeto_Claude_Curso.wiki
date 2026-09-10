# ADR-0002 — Proxy Node local para esconder segredos

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

- **Status:** Aceito

## Contexto

Chat com IA (Gemini) e previsão do tempo (OpenWeatherMap) exigem chaves de API.
Uma chave em JavaScript de front-end fica visível a qualquer visitante. O
requisito de arquivo único ([ADR-0001](ADR-0001-Arquivo-Unico-Estatico)) não
pode comprometer os segredos.

## Decisão

Introduzir um **proxy Node puro opcional** (`server.js`, zero dependências) que:
lê as chaves do `.env` (`server.js:28`, `server.js:45`), serve `Dashboards/`
como estático (`server.js:244`) e expõe três rotas de proxy — `/api/config`,
`/api/weather`, `/api/chat` (`server.js:274`+). O front-end só fala com
`/api/*` na mesma origem (`index.html:2328`). `/api/config` devolve apenas
booleanos de disponibilidade — **nunca** a chave (`server.js:274`).

## Consequências

**Positivas**
- Segredos ficam no servidor; o browser recebe só flags.
- Sem o servidor, o painel continua completo — só chat e clima se desligam,
  com aviso (`index.html:2678`, `index.html:2325`).
- Defesas embutidas: bind em `127.0.0.1` (`server.js:319`), barreira de path
  traversal (`server.js:248`), mascaramento de chave em erro de upstream
  (`server.js:106`), teto de corpo de 256 KB (`server.js:63`).

**Negativas / limites**
- Chat e clima exigem rodar `node server.js` e acessar por `http://localhost`.
- É responsabilidade de quem opera não expor o proxy à rede pública sem
  proteção adicional.

## Regra permanente

Nunca introduzir um `config.js` com chaves nem embutir chave no HTML. Novo
serviço externo que precise de segredo entra como **nova rota de proxy** no
`server.js` (ver `CLAUDE.md`).

## Veja também
- [Integrações externas](Arquitetura-Integracoes-Externas)
- [API HTTP](Referencia-API-HTTP)
- [Segurança](Operacao-Seguranca)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
