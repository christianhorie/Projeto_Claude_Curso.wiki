# Segurança

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## Gestão de segredos

| Segredo | Onde vive | Chega ao browser? |
| --- | --- | --- |
| `GEMINI_API_KEY` | `.env` (servidor) | Não (`server.js:274`). |
| `OPENWEATHER_API_KEY` | `.env` (servidor) | Não. |
| Supabase publishable key | `index.html:2225` | Sim — **por design**, não é segredo. |
| Supabase secret key (`sb_secret_…`) | fora do repositório | Nunca. |

Regra de ouro: chave que precisa de sigilo entra no `.env` e só é acessível via
proxy. O `.gitignore` cobre `.env*` exceto `.env.example`.

### Defesas do proxy (`server.js`)

- **Flags, não chaves:** `/api/config` devolve só booleanos (`server.js:274`).
- **Eco de chave mascarado:** mensagens de upstream têm `key=`/`token=`
  substituídos por `***` antes de repassar (`server.js:106`).
- **Bind local:** escuta em `127.0.0.1` (`server.js:319`).
- **Path traversal barrado:** nada fora de `Dashboards/` é servido
  (`server.js:248`).
- **Teto de corpo:** 256 KB; conexão destruída acima disso (`server.js:63`).
- **Timeout de upstream:** 15–30 s via `AbortController` (`server.js:91`).

## Superfície de ataque

```mermaid
flowchart LR
  atk([Ator externo]) -->|/api/chat| proxy[server.js]
  atk -->|POST insert| supa[Supabase RLS]
  proxy -->|chave oculta| ext[Gemini / OWM]
  supa -->|só INSERT anon| tbl[(suporte_mensagens)]
```

| Vetor | Mitigação atual | Resíduo |
| --- | --- | --- |
| Injeção via dados do CSV no prompt | `SYSTEM_PROMPT` manda ignorar instruções nos dados (`server.js:172`) | Depende do modelo obedecer. |
| Abuso de `/api/chat` (custo) | Sem rate limit no código | Rate limit é responsabilidade do deploy. |
| Spam no formulário de suporte | CHECKs de tamanho + RLS só de INSERT | Qualquer visitante pode inserir linhas. |
| Path traversal nos estáticos | Barreira em `serveStatic` | — |
| XSS via conteúdo importado | `esc()` em toda saída de texto (`index.html:1070`) | Revisar novos `innerHTML`. |

## Achado — chave Supabase publishable exposta {#supabase}

Há uma chave em `index.html:2225`:

```
SUPABASE.key = "sb_publishable_****************" (mascarada nesta documentação)
```

**Avaliação:** é uma *publishable key* (`sb_publishable_…`), projetada para
viver no front-end. **Não é um segredo** — o próprio comentário do código
explica (`index.html:2218`). Quem protege a tabela é a **RLS** do Postgres, não
a chave: só `INSERT` nas quatro colunas do formulário, sem `SELECT/UPDATE/
DELETE` para `anon`. A chave pública não lê nem altera nada.

**Ainda assim, atenção operacional:**
- Confirme que a RLS está de fato ativa em produção — sem ela, a chave pública
  permitiria leitura/alteração.
- A chave *secreta* (`sb_secret_…` / service_role) **jamais** pode entrar no
  `index.html` nem no repositório.
- Se o spam de INSERT virar problema, use Turnstile/captcha ou Edge Function
  com rate limit — nunca troque por uma chave secreta no front-end.

Ver [ADR-0003](ADR-0003-Suporte-Supabase-sem-Backend).

## LGPD

A tabela `suporte_mensagens` guarda **PII**: `nome` e `email`
(`index.html:2272`). Consequências a preservar:

- A data (`enviado_em`) é sempre `default now()` do banco — o cliente não a
  envia (`index.html:2270`), evitando falsificação e retenção indevida.
- Leitura das mensagens só pelo painel do Supabase ou com a chave secreta.
- Retenção: definir política de expurgo (não há hoje — ver
  [backlog](Meta-Backlog-de-Melhorias)).
- O clima persiste apenas a coordenada resolvida em `localStorage`, nenhum
  outro dado pessoal (`index.html:2438`).

## Veja também
- [Integrações externas](Arquitetura-Integracoes-Externas)
- [Configuração](Referencia-Configuracao)
- [ADR-0002 — Proxy local para segredos](ADR-0002-Proxy-Local-para-Segredos)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
