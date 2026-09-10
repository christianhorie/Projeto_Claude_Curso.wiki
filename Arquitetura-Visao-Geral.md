# Visão geral da arquitetura

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## Contexto

O produto é um dashboard analítico de **consumo de bebidas alcoólicas por
país**. Ele não embute dados: o usuário importa um CSV e o painel calcula
estatísticas, correlações e visualizações no próprio browser. Dois recursos
opcionais — chat com IA e previsão do tempo — dependem de um proxy local que
guarda as chaves de API.

Princípios de projeto que atravessam todo o sistema:

1. **Um único arquivo de produto.** Toda a aplicação vive em
   `Dashboards/index.html` — CSS e JS inline, sem build, bundler ou bibliotecas
   de runtime. Ver [ADR-0001](ADR-0001-Arquivo-Unico-Estatico).
2. **Segredos nunca vão ao browser.** As chaves ficam no `.env`, lidas por
   `server.js`; o front-end só fala com `/api/*`. Ver
   [ADR-0002](ADR-0002-Proxy-Local-para-Segredos).
3. **Nada de dataset embutido.** O único dado pré-carregado é a geografia
   (`window.NITRO_GEO`). Requisito do cliente. Ver
   [ADR-0004](ADR-0004-Sem-Dataset-Embutido).

## Diagrama de contexto (C4 nível 1)

```mermaid
flowchart LR
  user([Usuário / analista])
  subgraph Produto
    html[index.html<br/>SPA estática]
    server[server.js<br/>proxy Node]
  end
  gemini[Google Gemini]
  owm[OpenWeatherMap]
  supa[Supabase REST]
  fonts[Google Fonts CDN]

  user -->|importa CSV, interage| html
  html -->|/api/chat, /api/weather, /api/config| server
  html -->|POST insert suporte_mensagens| supa
  html -->|Poppins| fonts
  server -->|x-goog-api-key| gemini
  server -->|appid| owm
```

> **Nuance de "zero dependências".** O produto não tem dependências de
> **runtime JavaScript** nem build. Ainda assim, ao abrir a página, o browser
> faz três tipos de requisição externa: a fonte Poppins do Google Fonts
> (`index.html:9`), o `POST` do formulário de suporte ao Supabase
> (`index.html:2285`) e — só quando servido por HTTP — as chamadas ao proxy
> `/api/*`. Ver [Integrações externas](Arquitetura-Integracoes-Externas).

## Contêineres (C4 nível 2)

| Contêiner | Tecnologia | Responsabilidade | Fonte |
| --- | --- | --- | --- |
| SPA estática | HTML + CSS + JS puro | Importar CSV, calcular estatística, renderizar gráficos, chat e clima | `Dashboards/index.html` |
| Proxy local | Node 18+ (`http`, `fs`, `path`) | Servir estáticos, esconder chaves, encaminhar a Gemini e OpenWeatherMap | `server.js` |
| Armazenamento de suporte | Supabase (Postgres + RLS) | Receber mensagens do formulário "Falar com o suporte" | Tabela `suporte_mensagens` |

O proxy é **opcional**: aberto por `file://`, o painel funciona por completo,
apenas com chat e clima desligados e um aviso na interface
(`index.html:2325`, `index.html:2678`).

## Modos de execução

```mermaid
flowchart TD
  A{Como o index.html<br/>foi aberto?} -->|file://| B[Modo offline]
  A -->|http:// via server.js| C[Modo completo]
  B --> B1[CSV, gráficos, export, suporte: OK]
  B --> B2[Chat e clima: desligados com aviso]
  C --> C1[Tudo do modo offline]
  C --> C2[/api/config liga chat e clima/]
```

A distinção é feita em `index.html:2325` (`API_ON = location.protocol ===
'http:' || 'https:'`). Em `file://`, `API_ON` é `false` e o boot nem tenta
`/api/config` (`index.html:2678`).

## Limites do sistema

- **Não há autenticação de usuário.** O painel é anônimo; a única persistência
  é `localStorage` para a última coordenada de clima (`index.html:2438`).
- **Não há banco de dados de negócio.** Os dados analíticos existem apenas em
  memória (objeto `S`, `index.html:1093`) durante a sessão.
- **O único dado que sai da máquina** sem passar pelo proxy é a mensagem de
  suporte (contém PII — ver [Segurança](Operacao-Seguranca)).

## Veja também
- [Componentes](Arquitetura-Componentes)
- [Fluxo de dados](Arquitetura-Fluxo-de-Dados)
- [Decisões de arquitetura](ADR-Indice)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
