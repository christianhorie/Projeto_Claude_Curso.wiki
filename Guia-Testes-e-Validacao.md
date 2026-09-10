# Testes e validação

_Atualizado em: 2026-09-10 · Responsável: agente doc-site-alcohol_

## O que existe

**Não há build, lint nem suíte de testes automatizados** (ver `README.md` e
`CLAUDE.md`). A validação é manual e assistida pelo console. Há um validador de
paleta da skill `dataviz` (`scripts/validate_palette.js`), invocado apenas ao
mexer em cores.

## Roteiro de validação manual

Após qualquer mudança, percorra:

### Importação (§2)

- [ ] Importar `Dados/drinks.csv` — 193 países, UI revelada.
- [ ] Importar CSV com `;` e outro com `\t` — `sniffDelim` deve acertar (`index.html:1193`).
- [ ] Importar CSV com decimal pt-BR (`4,9`) — `toNum` converte (`index.html:1236`).
- [ ] Importar CSV sem uma coluna obrigatória — painel de erro com o cabeçalho lido (`index.html:1255`).
- [ ] Importar CSV com país fora da geografia — entra como `Não classificado`, some do mapa, aparece na tabela (`index.html:1277`).
- [ ] Importar arquivo com linhas duplicadas — aviso de "linhas ignoradas" no console (`index.html:1286`).

### Filtros e render (§4–§15)

- [ ] Trocar métrica (`1`–`4`) recomputa o domínio e o slider (`index.html:2701`).
- [ ] Desmarcar todos os continentes menos um — não deixa zerar (`index.html:1444`).
- [ ] Faixa vazia mostra "Nenhum país atende aos filtros" (`index.html:2078`).
- [ ] `R` redefine tudo, inclusive `aria-pressed` (`index.html:2159`).
- [ ] Exportar e reabrir o CSV exportado — round-trip com 9 colunas (`index.html:2186`).

### Serviços externos (§17–§19)

- [ ] Por `file://`: chat e clima desligados com aviso (`index.html:2678`).
- [ ] Por `http://localhost`: `/api/config` liga os recursos disponíveis.
- [ ] Chat responde **só** sobre a seleção ativa; trocar filtro muda a resposta.
- [ ] Fita de contexto reflete os filtros atuais (`index.html:2585`).
- [ ] Clima por cidade e por geolocalização; recusa de localização cai para busca manual (`index.html:2454`).

### Acessibilidade

- [ ] Navegação por teclado com foco visível.
- [ ] `prefers-reduced-motion` suprime a animação de contagem (`index.html:1527`).
- [ ] Tabela serve de alternativa textual aos gráficos.
- [ ] Impressão (Ctrl+P) usa os estilos de print.

## Validação de contexto do chat

Como o chat só enxerga `aiContexto()`, valide a fidelidade do texto enviado:
abra o painel de IA e confira a **fita de contexto** — ela mostra exatamente o
recorte (`index.html:2595`). Acima de 250 países, o contexto leva só as pontas
do ranking (`index.html:2519`).

## Lacuna conhecida

Não há testes de regressão para a matemática estatística
(`stats`/`pearson`/`pValue`). Uma suíte mínima está no
[backlog](Meta-Backlog-de-Melhorias).

## Veja também
- [Desenvolvimento](Guia-Desenvolvimento)
- [Troubleshooting](Guia-Troubleshooting)

---
[🏠 Home](Home) · [Arquitetura](Arquitetura-Visao-Geral) · [Referência](Referencia-API-HTTP) · [Guias](Guia-Primeiros-Passos) · [Operação](Operacao-Execucao-e-Deploy) · [Contribuição](Contribuicao-Padroes-de-Codigo)
