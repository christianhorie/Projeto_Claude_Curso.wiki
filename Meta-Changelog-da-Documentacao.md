# Changelog da documentação

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Histórico das execuções do agente `doc-site-alcohol`. Mais recente no topo.

## 2026-09-10 — Execução inicial (bootstrap completo)

- **Commit de referência:** `94d5cf7` (branch `master`).
- **Skill:** `anthropic-skills:code-documentation-doc-generate` carregada e
  seguida (análise de código, referência de API, diagramas, guias).
- **Estado anterior:** não havia pasta `docs/`. Primeira execução do agente.

### Levantamento de código

Lidos: `server.js` (integral), `Dashboards/index.html` (§1–§19 e markup do
suporte), `CLAUDE.md`, `README.md`, `.env.example`, `.gitignore`,
`Dados/drinks.csv`, `Dados/nitro_consumo_alcool_selecao_2026-09-08.csv`, e o
inventário de `.claude/skills/`.

### Arquivos criados (24)

- `README.md` (hub)
- `arquitetura/`: `visao-geral.md`, `componentes.md`, `fluxo-de-dados.md`,
  `integracoes-externas.md`
- `arquitetura/decisoes/`: `README.md`, `ADR-0001` … `ADR-0004`
- `referencia/`: `api-http.md`, `modulos-frontend.md`, `modelo-de-dados.md`,
  `configuracao.md`
- `guias/`: `primeiros-passos.md`, `desenvolvimento.md`, `testes-e-validacao.md`,
  `troubleshooting.md`
- `operacao/`: `execucao-e-deploy.md`, `seguranca.md`
- `contribuicao/`: `padroes-de-codigo.md`, `fluxo-de-trabalho.md`
- `_meta/`: `cobertura.md`, `changelog-docs.md`, `backlog-melhorias.md`

### Achados relevantes

1. **Divergência CLAUDE.md × código:** `CLAUDE.md:136` descreve o suporte via
   `POST /api/suporte` em `server.js` (§5), mas essa rota **não existe**. O
   suporte grava direto no Supabase a partir do browser (`index.html:2285`).
2. **Divergência README.md × código:** `README.md:83` descreve o suporte como
   "confirmação local / TODO", também desatualizado.
3. **Nuance "zero dependências":** o produto não tem dependências de runtime JS
   nem build, mas faz fetch a Google Fonts (CDN), Supabase e `/api/*`.
4. **Achado de segurança:** chave `sb_publishable_…` exposta em
   `index.html:2225`. É uma *publishable key* (não segredo, por design);
   documentada **mascarada** em `operacao/seguranca.md`. A proteção real é a RLS
   do Postgres. A chave secreta não está no repositório.

Itens 1–3 exigem editar arquivos-fonte na raiz e ficaram no
[backlog](Meta-Backlog-de-Melhorias) (P1) para decisão humana. A documentação em
`docs/` já reflete o código real.

### Observações de processo

- Nenhum commit ou push realizado — mudanças deixadas na árvore de trabalho.
- Ponteiros `arquivo:linha` capturados no commit `94d5cf7`; revalidar na
  próxima execução se `index.html` for editado.

## Veja também
- [Cobertura](Meta-Cobertura)
- [Backlog de melhorias](Meta-Backlog-de-Melhorias)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
