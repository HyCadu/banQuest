# Revisão técnica — U7 Governança de TI

## 1. O que foi feito

Pacote `app/src/main/assets/content/u7-governanca-ti.json` no formato por conceitos, cobrindo as 5 lições da Unidade 7 e ligando as **19 questões oficiais** de `content/provas/` aos seus conceitos.

| Lição | Título | Conceitos | Aprender | Praticar | Prova (IA) | Oficiais (total / visíveis) |
|---|---|---:|---:|---:|---:|---|
| `u7l1` | Projetos e portfólio | 5 | 10 | 10 | 4 | 7 / 4 |
| `u7l2` | ITIL e melhoria contínua | 4 | 9 | 11 | 4 | 3 / 3 |
| `u7l3` | COBIT e planejamento de TI | 4 | 8 | 12 | 4 | 5 / 3 |
| `u7l4` | Gestão financeira e de riscos | 5 | 10 | 10 | 4 | 1 / 1 |
| `u7l5` | Contratações, arquitetura corporativa e TOGAF | 5 | 10 | 10 | 4 | 3 / 1 |
| **Total** | | **23** | **47** | **53** | **20** | **19 / 12** |

## 2. Questões oficiais ligadas aos conceitos

- `access-banestes-2024-q77` → `u7l1c3`
- `access-banestes-2024-q78` → `u7l3c2`
- `access-banestes-2024-q80` → `u7l3c3`
- `fcc-dperr-2015-q55` → `u7l1c2` (flag `versao_antiga`)
- `fcc-dperr-2015-q56` → `u7l2c2` (flag `versao_citada_anterior`)
- `fcc-dperr-2015-q57` → `u7l3c2` (flag `versao_antiga`)
- `fcc-teresina-2016-q26` → `u7l2c3` (flag `versao_citada_anterior`)
- `fcc-teresina-2016-q44` → `u7l1c2` (flag `versao_antiga`)
- `fcc-teresina-2016-q45` → `u7l2c3` (flag `versao_citada_anterior`)
- `fcc-teresina-2016-q46` → `u7l5c1` (flag `fora_do_edital`)
- `fcc-teresina-2016-q48` → `u7l3c1` (flag `versao_citada_anterior`)
- `fcc-teresina-2016-q49` → `u7l3c2` (flag `versao_antiga`)
- `fcc-teresina-2016-q50` → `u7l5c4`
- `fcc-teresina-2016-q51` → `u7l5c1` (flag `fora_do_edital`)
- `fgv-banestes-2018-q79` → `u7l1c1`
- `fgv-banestes-2018-q87` → `u7l1c3` (flag `versao_antiga`)
- `idecan-banestes-2012-q45` → `u7l1c1`
- `idecan-banestes-2012-q46` → `u7l4c4`
- `idecan-banestes-2012-q57` → `u7l1c1`

## 3. Pontos de risco e normas conferidas

- `PMBOK 8ª edição` e `ITIL (Version 5)`: mantidos estritamente no plano conceitual (entrega de valor, tailoring, cocriação de valor, SLA, OLA, incidentes, melhoria contínua), sem afirmar estruturas não conferidas.
- `Lei nº 14.133/2021`: citada sem número de artigo (ETP, TR, critérios de desempenho e conformidade).
- `COBIT 2019`, `ABNT NBR ISO 31000:2018`, `TOGAF` (BDAT e ADM): alinhados à tabela da Parte 7 do guia.

## 4. O que o dono precisa conferir

- Revisar os exercícios `source: "ia"` e validar as ligações das 19 questões oficiais em `content/provas/`.
