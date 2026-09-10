# Cobertura da documentação

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Mapa de cada arquivo-fonte relevante para o(s) documento(s) que o cobrem.

| Arquivo-fonte | Coberto por | Cobertura |
| --- | --- | --- |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§1 estatística) | [modulos-frontend](Referencia-Modulos-Frontend), [padroes-de-codigo](Contribuicao-Padroes-de-Codigo) | Alta |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§2 importação) | [fluxo-de-dados](Arquitetura-Fluxo-de-Dados), [modelo-de-dados](Referencia-Modelo-de-Dados) | Alta |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§3 geometria) | [modelo-de-dados](Referencia-Modelo-de-Dados), [modulos-frontend](Referencia-Modulos-Frontend) | Média |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§4–§6 filtros/controles) | [fluxo-de-dados](Arquitetura-Fluxo-de-Dados), [modulos-frontend](Referencia-Modulos-Frontend) | Alta |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§7–§15 render) | [modulos-frontend](Referencia-Modulos-Frontend), [componentes](Arquitetura-Componentes) | Média |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§16 boot/suporte) | [componentes](Arquitetura-Componentes), [integracoes-externas](Arquitetura-Integracoes-Externas) | Alta |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (§17–§19 serviços/clima/chat) | [integracoes-externas](Arquitetura-Integracoes-Externas), [modulos-frontend](Referencia-Modulos-Frontend) | Alta |
| [`Dashboards/index.html`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dashboards/index.html) (`<style>`) | — | Baixa (só citada) |
| [`server.js`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/server.js) (todas as rotas) | [api-http](Referencia-API-HTTP), [componentes](Arquitetura-Componentes) | Alta |
| [`.env`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/.env) / [`.env.example`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/.env.example) | [configuracao](Referencia-Configuracao), [seguranca](Operacao-Seguranca) | Alta |
| [`Dados/drinks.csv`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dados/drinks.csv) | [modelo-de-dados](Referencia-Modelo-de-Dados) | Alta |
| `Dados/nitro_consumo_alcool_*.csv` | [modelo-de-dados](Referencia-Modelo-de-Dados#csv-de-exportação) | Alta |
| [`Dados/nitro_brand_book_by_pomelli.pdf`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/Dados/nitro_brand_book_by_pomelli.pdf) | [padroes-de-codigo](Contribuicao-Padroes-de-Codigo) | Baixa (referência de cores) |
| [`.gitignore`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/.gitignore) | [fluxo-de-trabalho](Contribuicao-Fluxo-de-Trabalho), [execucao-e-deploy](Operacao-Execucao-e-Deploy) | Alta |
| `.claude/skills/*` | [fluxo-de-trabalho](Contribuicao-Fluxo-de-Trabalho) | Média |
| [`CLAUDE.md`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/CLAUDE.md) | Todos (fonte de convenções) | Alta |
| [`README.md`](https://github.com/christianhorie/Projeto_Claude_Curso/blob/master/README.md) | [README docs](Home) | Alta |
| `Jornal/` | — | Não coberto (vazia) |
| `Referencias/` | Citada como vazia | Não aplicável |

## Lacunas de cobertura

- O CSS (`index.html:10`–`661`) é citado, mas não há documento que detalhe os
  tokens de tema e o sistema de componentes. Ver
  [backlog](Meta-Backlog-de-Melhorias).
- As funções de render individuais (§7–§15) têm resumo, não detalhamento de
  cada SVG. Ver backlog.

## Veja também
- [Changelog da documentação](Meta-Changelog-da-Documentacao)
- [Backlog de melhorias](Meta-Backlog-de-Melhorias)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
