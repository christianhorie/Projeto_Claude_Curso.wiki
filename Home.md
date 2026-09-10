# Documentação técnica — Deixa Comigo Bebidas

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

Hub de navegação da documentação do **Dashboard de Consumo de Bebidas
Alcoólicas** da Nitro / "Deixa Comigo Bebidas". Público-alvo: a equipe técnica
interna. Toda afirmação técnica aqui está ancorada em `arquivo:linha` do
código-fonte.

> **O que é o produto, em uma frase.** Um único arquivo estático
> (`Dashboards/index.html`, ~2.700 linhas) que importa um CSV de consumo de
> álcool por país e o explora em mapa, correlação, ranking, distribuição e
> tabela — com um proxy Node opcional (`server.js`) para chat com IA (Gemini)
> e previsão do tempo (OpenWeatherMap).

## Mapa da documentação

### Arquitetura
- [Visão geral](Arquitetura-Visao-Geral) — contexto, contêineres, limites do sistema.
- [Componentes](Arquitetura-Componentes) — anatomia do `index.html` e do `server.js`.
- [Fluxo de dados](Arquitetura-Fluxo-de-Dados) — importação do CSV → estado → render → export.
- [Integrações externas](Arquitetura-Integracoes-Externas) — Gemini, OpenWeatherMap, Supabase, contratos e falhas.
- [Decisões de arquitetura (ADRs)](ADR-Indice) — o porquê das escolhas estruturais.

### Referência
- [API HTTP](Referencia-API-HTTP) — cada rota de `server.js`: método, parâmetros, respostas, erros.
- [Módulos do front-end](Referencia-Modulos-Frontend) — funções e objetos do JS inline por seção.
- [Modelo de dados](Referencia-Modelo-de-Dados) — schema do CSV, `NITRO_GEO`, estruturas em memória.
- [Configuração](Referencia-Configuracao) — variáveis de ambiente, flags e portas.

### Guias
- [Primeiros passos](Guia-Primeiros-Passos) — do zero ao dashboard rodando.
- [Desenvolvimento](Guia-Desenvolvimento) — como alterar com segurança e as convenções obrigatórias.
- [Testes e validação](Guia-Testes-e-Validacao) — o que existe e o que validar manualmente.
- [Troubleshooting](Guia-Troubleshooting) — sintoma → causa → correção.

### Operação
- [Execução e deploy](Operacao-Execucao-e-Deploy) — como rodar e publicar.
- [Segurança](Operacao-Seguranca) — segredos, superfície de ataque, LGPD.

### Contribuição
- [Padrões de código](Contribuicao-Padroes-de-Codigo) — convenções que não podem quebrar.
- [Fluxo de trabalho](Contribuicao-Fluxo-de-Trabalho) — branches, commits e PRs.

### Meta
- [Cobertura](Meta-Cobertura) — mapa arquivo-fonte → documento que o cobre.
- [Changelog da documentação](Meta-Changelog-da-Documentacao) — histórico das execuções do agente.
- [Backlog de melhorias](Meta-Backlog-de-Melhorias) — lacunas conhecidas, priorizadas.

## Como esta documentação está organizada

```mermaid
flowchart TD
  R[README hub] --> A[arquitetura/]
  R --> Ref[referencia/]
  R --> G[guias/]
  R --> O[operacao/]
  R --> C[contribuicao/]
  R --> M[_meta/]
  A --> ADR[decisoes/ ADRs]
```

## Fontes canônicas no repositório

| Arquivo | Papel |
| --- | --- |
| `Dashboards/index.html` | O entregável: UI, estado, gráficos, chat e clima (JS/CSS inline). |
| `server.js` | Proxy Node opcional que guarda os segredos e serve os estáticos. |
| `CLAUDE.md` | Guia para agentes; contém contexto de arquitetura e convenções. |
| `README.md` | Visão geral no topo do repositório. |
| `.env.example` | Modelo das variáveis de ambiente. |
| `Dados/` | CSV de teste (`drinks.csv`), brand book e exportações. |

> **Aviso de veracidade.** `CLAUDE.md` e `README.md` (na raiz do projeto)
> contêm hoje afirmações desatualizadas sobre o formulário de suporte — ver
> [Integrações externas](Arquitetura-Integracoes-Externas#suporte-supabase)
> e o [backlog](Meta-Backlog-de-Melhorias). Esta documentação descreve o
> **código como está**, não o que os guias dizem.

## Veja também
- [Visão geral da arquitetura](Arquitetura-Visao-Geral)
- [Primeiros passos](Guia-Primeiros-Passos)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
