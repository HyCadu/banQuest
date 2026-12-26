# Revisão técnica — U6 Segurança da informação e LGPD

## 1. O que foi feito

Pacote `app/src/main/assets/content/u6-seguranca-lgpd.json` no formato por conceitos, cobrindo as 6 lições da Unidade 6 e ligando as **13 questões oficiais** de `content/provas/` aos seus respectivos conceitos.

| Lição | Título | Conceitos | Aprender | Praticar | Prova (IA) | Oficiais |
|---|---|---:|---:|---:|---:|---:|
| `u6l1` | Conceitos e gestão de riscos | 5 | 10 | 10 | 4 | 4 |
| `u6l2` | Criptografia e certificados | 5 | 10 | 10 | 4 | 3 |
| `u6l3` | Controle de acesso e identidade | 5 | 10 | 10 | 4 | 2 |
| `u6l4` | Proteção de redes e ataques | 6 | 12 | 12 | 4 | 3 |
| `u6l5` | Monitoramento e resposta a incidentes | 5 | 10 | 10 | 5 | 0 |
| `u6l6` | LGPD | 5 | 10 | 10 | 4 | 1 |
| **Total** | | **31** | **62** | **62** | **25** | **13** |

## 2. Questões oficiais ligadas aos conceitos

- `fcc-teresina-2016-q24` → `u6l1c2`
- `fcc-teresina-2016-q25` → `u6l1c2`
- `fgv-banestes-2018-q90` → `u6l1c2`
- `fgv-banestes-2018-q80` → `u6l1c3`
- `fcc-teresina-2016-q35` → `u6l2c2`
- `fcc-dperr-2015-q35` → `u6l2c3`
- `fcc-dperr-2015-q34` → `u6l2c5`
- `fcc-dperr-2015-q53` → `u6l3c1`
- `fcc-dperr-2015-q54` → `u6l3c1`
- `fgv-banestes-2018-q81` → `u6l4c5`
- `fcc-teresina-2016-q28` → `u6l4c6`
- `fcc-teresina-2016-q29` → `u6l4c6`
- `fgv-banestes-2021-q60` → `u6l6c5`

## 3. Pontos de risco e normas conferidas

- Normas citadas exatamente conforme a tabela do edital (`docs/GUIA_TRILHA_COM_IA.md` Parte 7): ABNT NBR ISO/IEC `27001:2024`, `27002:2022`, `27005:2023`, `27017:2016`, `27035-1:2023`, `NIST SP 800-61 Rev. 3` (integrado às 6 funções do CSF 2.0, sem usar as fases antigas da Rev. 2), `OWASP Top 10:2021` e `LGPD (Lei nº 13.709/2018)`.
- Nenhum número de controle ISO nem número de artigo da LGPD foi citado.

## 4. O que o dono precisa conferir

- Revisar os exercícios `source: "ia"` e validar as ligações das 13 questões oficiais em `content/provas/`.
