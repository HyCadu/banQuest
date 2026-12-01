# Revisão técnica — U3: Engenharia de software e ágil (`u3-engenharia-software`)

## 1. O que foi feito
- Pacote `app/src/main/assets/content/u3-engenharia-software.json` gerado no formato por conceitos (5 lições, 28 conceitos, 168 exercícios inéditos com `source: "ia"` e `reviewed: false`).
- Distribuição por lição:
  - `u3l1` (**Processos de software**): 5 conceitos, 30 exercícios (10 `aprender`, 10 `praticar`, 10 `prova`).
  - `u3l2` (**Requisitos, UML e BPMN**): 7 conceitos, 42 exercícios (14 `aprender`, 14 `praticar`, 14 `prova`).
  - `u3l3` (**Scrum, Kanban e XP**): 5 conceitos, 30 exercícios (10 `aprender`, 10 `praticar`, 10 `prova`).
  - `u3l4` (**Testes e gestão de configuração**): 6 conceitos, 36 exercícios (12 `aprender`, 12 `praticar`, 12 `prova`).
  - `u3l5` (**Qualidade e rastreabilidade**): 5 conceitos, 30 exercícios (10 `aprender`, 10 `praticar`, 10 `prova`).
- Calibração de estilo e tópicos feita usando como referência (sem cópia) as questões da apostila `OP-125NV-26` (Conhecimentos Específicos: Q1–Q21 e Q82–Q87).
- Todas as 49 questões oficiais de provas anteriores (`content/provas/*.json`) da unidade `u3` foram vinculadas ao respectivo `concept` (`u3lMcK`), e `app/src/main/assets/provas/provas-anteriores.json` foi regenerado via `tools/build_provas.py`.

## 2. Cobertura do edital (Anexo IV, cargo 04)
- **Processos e modelos:** CMMI-DEV v2.0 (`u3l1c3`), ABNT NBR ISO/IEC/IEEE 12207:2021 (`u3l1c2`), MR-MPS-SW versão 2023 (`u3l1c4`), ciclos de vida e adaptação (`u3l1c1`, `u3l1c5`).
- **Requisitos e modelagem:** requisitos funcionais, não funcionais e de negócio (`u3l2c1`), elicitação (`u3l2c2`), análise, negociação e validação (`u3l2c3`), UML 2.5 estrutural e comportamental (`u3l2c4`, `u3l2c5`), BPMN (`u3l2c6`), dados estruturados, semiestruturados (XML, JSON) e não estruturados (`u3l2c7`).
- **Métodos ágeis:** Manifesto Ágil, entrega incremental e MVP (`u3l3c1`), Scrum papéis, artefatos e eventos (`u3l3c2`, `u3l3c3`), Kanban, WIP e métricas de fluxo (`u3l3c4`), XP e dívida técnica (`u3l3c5`).
- **Testes e configuração:** testes funcionais, não funcionais, unitário, integração, sistema, aceitação (`u3l4c1`), desempenho, carga e estresse (`u3l4c2`), segurança e usabilidade (`u3l4c3`), gestão da configuração (`u3l4c4`), versionamento semântico (`u3l4c5`) e code review (`u3l4c6`).
- **Qualidade e documentação:** ISO/IEC 25010:2024 (`u3l5c1`), rastreabilidade e MRR (`u3l5c2`), low-code e no-code (`u3l5c3`), documentação técnica e dicionário de dados (`u3l5c4`), métricas e Pontos de Função (`u3l5c5`).

## 3. Pontos de risco
- **Normas recentes / versões:** `CMMI-DEV v2.0`, `ABNT NBR ISO/IEC/IEEE 12207:2021`, `MR-MPS-SW versão 2023` e `ISO/IEC 25010:2024` foram mantidas em nível conceitual seguro (propósito, escalas e características confirmadas no edital), sem inventar códigos de processo ou subcaracterísticas duvidosas.
- **Scrum:** seguido o Guia do Scrum 2020 (responsabilidades, artefatos e seus compromissos).

## 4. O que o dono precisa conferir
- Revisar tecnicamente as 168 questões inéditas para aprovação (`reviewed: true`).
- Conferir o vínculo de `concept` nas 49 questões oficiais de `u3` em `content/provas/*.json`.
