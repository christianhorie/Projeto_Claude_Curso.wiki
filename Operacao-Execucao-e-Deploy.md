# Execução e deploy

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## Modos de execução

```mermaid
flowchart TD
  A[Entregável] --> B[file:// duplo clique]
  A --> C[node server.js local]
  A --> D[hospedagem estática + proxy]
  B --> B1[Painel completo; sem chat/clima]
  C --> C1[Painel + chat + clima em localhost:4173]
  D --> D1[Painel público; suporte via Supabase]
```

### 1. Local, sem servidor

```bash
start Dashboards/index.html
```

Tudo funciona menos chat e clima (`index.html:2325`). O formulário de suporte
funciona (grava direto no Supabase).

### 2. Local, com servidor

```bash
cp .env.example .env
node server.js            # escuta 127.0.0.1:4173
```

O servidor faz bind em `127.0.0.1` (`server.js:319`) — **não** aceita conexões
externas por padrão. O console mostra o estado de Gemini e Clima.

### 3. Hospedagem

Duas formas, conforme a necessidade de chat/clima:

- **Só o painel:** publique `Dashboards/index.html` em qualquer host estático.
  O suporte continua funcionando (Supabase direto). Chat e clima ficam
  desligados, pois não há `/api/*`.
- **Painel + chat + clima:** é preciso um processo Node com o `.env` e as
  rotas de proxy no ar, servido por HTTPS. Exponha o proxy com cuidado — ver
  ressalvas em [Segurança](Operacao-Seguranca).

## Checklist de deploy

- [ ] `.env` presente no servidor e **fora** do controle de versão.
- [ ] Node 18+ no host (fetch nativo — `server.js:91`).
- [ ] `PORT` ajustado se 4173 estiver ocupada.
- [ ] Se público: HTTPS na frente e avaliação de rate limit para `/api/chat`.
- [ ] Tabela `suporte_mensagens` com RLS ativa (só `INSERT` para `anon`).
- [ ] Exportações `Dados/nitro_consumo_alcool_*.csv` não versionadas (`.gitignore`).

## Cache e headers

- Estáticos: `cache-control: no-cache` + `nosniff` (`server.js:257`).
- Respostas JSON: `cache-control: no-store` (`server.js:65`).

## Dependências operacionais

Nenhuma dependência npm. A única cadeia externa em runtime: Google Fonts (CDN,
com fallback), APIs de proxy e Supabase. Ambiente sem Python; para PDFs usar o
`pdftotext` do mingw64 do Git (ver `CLAUDE.md`).

## Veja também
- [Configuração](Referencia-Configuracao)
- [Segurança](Operacao-Seguranca)
- [Primeiros passos](Guia-Primeiros-Passos)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
