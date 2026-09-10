# Backlog de melhorias

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Lacunas conhecidas e itens adiados, priorizados. Prioridade: **P1** (alta),
**P2** (média), **P3** (baixa).

## Divergências código × guias-fonte (P1)

| # | Item | Razão | Onde |
| --- | --- | --- | --- |
| 1 | `CLAUDE.md` descreve o suporte como `POST /api/suporte` em `server.js` (§5) | Essa rota não existe; grava direto no Supabase | `CLAUDE.md:136`, `index.html:2285` |
| 2 | `README.md` descreve o suporte como "confirmação local / TODO" | Já implementado com Supabase | `README.md:83`, `index.html:2231` |
| 3 | `CLAUDE.md`/`README.md` dizem "sem CDN / sem fetch em runtime" | Há CDN de fonte (`index.html:9`) e fetch a Supabase/`/api` | `CLAUDE.md:10` |

> Estes três itens exigem editar arquivos-fonte na raiz (fora de `docs/`).
> Registrados aqui para decisão humana; a documentação em `docs/` já reflete o
> código real.

## Aprofundamento técnico (P2)

| # | Item | Razão |
| --- | --- | --- |
| 4 | Documento dedicado ao CSS: tokens de tema, breakpoints, componentes | O `<style>` (`index.html:10`–`661`) só é citado. |
| 5 | Detalhar cada função de render (§7–§15): entradas, SVG gerado, casos de borda | Hoje há resumo em [modulos-frontend](Referencia-Modulos-Frontend). |
| 6 | Diagrama de estados do mapa (zoom/pan, classificação, antimeridiano) | `renderMap`/`zoomAt`/`GEOPATH` merecem sequência própria. |
| 7 | Tabela de todos os finishReason do Gemini e o mapeamento para fallback | Aprofunda [integracoes-externas](Arquitetura-Integracoes-Externas). |

## Testes (P2)

| # | Item | Razão |
| --- | --- | --- |
| 8 | Suíte mínima para `stats`/`pearson`/`pValue` com valores de referência | Não há teste da matemática (risco de regressão silenciosa). |
| 9 | Fixtures de CSV para o roteiro manual (delimitadores, decimais, colunas faltando) | Facilita a validação de [testes-e-validacao](Guia-Testes-e-Validacao). |

## Operação e segurança (P2/P3)

| # | Item | Prioridade | Razão |
| --- | --- | --- | --- |
| 10 | Política de retenção/expurgo da tabela `suporte_mensagens` (LGPD) | P2 | PII sem prazo de retenção documentado. |
| 11 | Verificar/documentar a definição real da RLS e das policies no Supabase | P2 | Documentado por inferência do código, não confirmado no banco. |
| 12 | Recomendação de rate limit para `/api/chat` em deploy público | P3 | Sem limite no código. |

## Higiene do repositório (P3)

| # | Item | Razão |
| --- | --- | --- |
| 13 | Avaliar remoção de `.env - Copia.example` | Duplicata de `.env.example`; risco de confusão. |
| 14 | `Referencias/` está vazia — decidir uso ou remover | Diretório sem conteúdo. |
| 15 | `Jornal/` sem conteúdo versionado — documentar propósito quando popular | Fora de cobertura hoje. |

## Não confirmado (candidatos a verificação)

- Números de linha de `index.html` podem mudar a cada edição do arquivo. A
  próxima execução deve revalidar os ponteiros `arquivo:linha` desta base.

## Veja também
- [Cobertura](Meta-Cobertura)
- [Changelog da documentação](Meta-Changelog-da-Documentacao)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
