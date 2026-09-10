# Primeiros passos

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## Pré-requisitos

| Recurso | Necessário para |
| --- | --- |
| Um navegador moderno | Usar o painel (obrigatório). |
| Node 18+ | Chat com IA e previsão do tempo (opcional). |
| Chave Gemini | Chat com IA. |
| Chave OpenWeatherMap | Previsão do tempo. |

Node 18+ é exigido porque `server.js` usa `fetch` nativo e `AbortController`
(`server.js:91`).

## Caminho 1 — só o painel (sem servidor)

```bash
start Dashboards/index.html      # Windows
```

O painel abre na tela inicial (dropzone). **Importe um CSV** para ver qualquer
dado — arraste o arquivo para a página ou clique em importar (tecla `O`). Use
`Dados/drinks.csv` como amostra. Chat e clima ficam desligados com aviso
(`index.html:2325`).

```mermaid
flowchart LR
  A[Abrir index.html] --> B[Tela inicial / dropzone]
  B -->|importar CSV| C[load → ingest]
  C --> D[Dashboard completo]
```

## Caminho 2 — painel completo (com chat e clima)

```bash
cp .env.example .env      # preencha GEMINI_API_KEY e OPENWEATHER_API_KEY
node server.js            # http://localhost:4173
```

Abra `http://localhost:4173`. No boot, o front-end chama `/api/config` e liga
os recursos disponíveis (`index.html:2683`). O console do servidor confirma o
estado de Gemini e Clima (`server.js:319`).

> As chaves ficam só no `.env`, no servidor — o browser nunca as recebe. Ver
> [Configuração](Referencia-Configuracao) e
> [ADR-0002](ADR-0002-Proxy-Local-para-Segredos).

## Primeiro uso do painel

1. Importe `Dados/drinks.csv`.
2. Troque a métrica com `1`–`4` (álcool puro, cerveja, destilados, vinho).
3. Filtre por continente (chips) ou fixe países (picker).
4. Ajuste a faixa de consumo no slider duplo.
5. Exporte a seleção ativa em CSV pelo botão de export.
6. Com o servidor no ar, tecle `G` e pergunte sobre a seleção.

## Verificação rápida

| Sintoma | O que significa |
| --- | --- |
| Só aparece a dropzone | Nenhum CSV importado ainda — normal. |
| Chat/clima com aviso "servidor desligado" | Aberto por `file://`; use o Caminho 2. |
| "GEMINI_API_KEY ausente" | `.env` sem a chave; ver [Troubleshooting](Guia-Troubleshooting). |

## Veja também
- [Execução e deploy](Operacao-Execucao-e-Deploy)
- [Troubleshooting](Guia-Troubleshooting)
- [Configuração](Referencia-Configuracao)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
