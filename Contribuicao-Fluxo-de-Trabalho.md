# Fluxo de trabalho

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## Repositório

Git, branch padrão `master`. O histórico mostra o uso de PRs com merge squash
(ex.: `b349a51 Merge pull request #2 …`).

## Branches

Trabalhe em branch de feature (ex.: `feat/<slug>`) e abra PR para `master`.
Não faça commit direto na branch padrão.

## Mensagens de commit — skill obrigatória

Toda mensagem de commit deste repositório — de pessoa ou de agente — segue a
skill `commit-fofinho-apocaliptico`
(`.claude/skills/commit-fofinho-apocaliptico/SKILL.md`): diminutivo, tom fofinho
e apocalíptico, muitos emojis, em pt-BR, mantendo a referência ao issue. Vale
também para o assunto do `gh pr merge --squash` e para títulos de PR.

> Corpo técnico da PR, issues, discussions e comentários de revisão continuam em
> **pt-BR objetivo** — o tom fofinho é só do título/assunto do commit.

Exemplo do histórico:

```
🧸☄️ Nascidinha a skillzinha do commitzinho fofo antes do fim 💖🔥
```

## O que não versionar

Coberto pelo `.gitignore`:

| Padrão | Motivo |
| --- | --- |
| `.env*` (exceto `.env.example`) | Segredos. |
| `Dados/nitro_consumo_alcool_*.csv` | Exportações são saída, não fonte. |
| `.claude/*` (exceto `.claude/skills/`) | Estado local do Claude Code; skills são convenção compartilhada. |

## Skills locais do projeto

| Skill | Papel |
| --- | --- |
| `commit-fofinho-apocaliptico` | Padrão de mensagens de commit. |
| `jornal-coleta` | Coleta de conteúdo para o `Jornal/`. |
| `jornal-formato` | Formatação do jornal. |

## Documentação

Esta documentação (`docs/`) é mantida pelo agente `doc-site-alcohol`, que roda
semanalmente. Ao alterar o código, atualize os documentos afetados e a
[cobertura](Meta-Cobertura). O agente **não faz commit** — as mudanças
ficam na árvore de trabalho para revisão humana.

## Veja também
- [Padrões de código](Contribuicao-Padroes-de-Codigo)
- [Desenvolvimento](Guia-Desenvolvimento)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
