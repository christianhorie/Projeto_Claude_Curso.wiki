# ADR-0003 — Formulário de suporte grava direto no Supabase

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

- **Status:** Aceito

## Contexto

O FAB "Falar com o suporte" precisa registrar mensagens de forma persistente.
Mas o requisito de arquivo estático
([ADR-0001](ADR-0001-Arquivo-Unico-Estatico)) obriga o formulário a funcionar
**tanto por `file://` quanto na versão hospedada, sem backend algum** — logo,
não pode depender do proxy `server.js`, que é opcional.

## Decisão

O `submit` grava **direto** na REST do Supabase a partir do browser:
`POST {url}/rest/v1/suporte_mensagens` com a **publishable key**
(`sb_publishable_…`) e `Prefer: return=minimal` (`index.html:2285`). A tabela é
protegida por **RLS**: `grant insert (nome, email, assunto, mensagem) to anon`
mais uma policy só de `INSERT`. Sem `SELECT/UPDATE/DELETE` para `anon`. `id` e
`enviado_em` ficam fora do privilégio do cliente — a data é sempre o
`default now()` do banco (`index.html:2270`).

## Consequências

**Positivas**
- Funciona sem servidor, em qualquer modo de abertura.
- A publishable key não é segredo (é feita para o front-end); quem protege é a
  RLS, não a chave.
- A chave pública não consegue ler nem alterar mensagem alguma.

**Negativas / limites aceitos**
- Qualquer visitante com a chave pode **inserir** linhas (spam). Mitigação
  atual: CHECKs de tamanho no banco, espelhados no cliente (`index.html:2258`).
  Se virar problema, a saída é Turnstile/captcha ou Edge Function com rate limit
  — **nunca** trocar por uma chave secreta no front-end.
- A tabela guarda PII (nome, e-mail) — tratar conforme a LGPD. Ver
  [Segurança](Operacao-Seguranca#achado--chave-supabase-publishable-exposta).

## Nota de veracidade

`CLAUDE.md` descreve esta gravação como `POST /api/suporte` em `server.js`, e o
`README.md` a descreve como TODO local. Ambos divergem do código atual, que
grava direto no Supabase. Corrigir esses dois arquivos-fonte está no
[backlog](Meta-Backlog-de-Melhorias).

## Veja também
- [Integrações externas](Arquitetura-Integracoes-Externas#suporte-supabase)
- [Segurança](Operacao-Seguranca)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
