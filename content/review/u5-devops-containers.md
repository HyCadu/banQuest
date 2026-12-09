# Revisão técnica — U5 DevOps e containers

## 1. O que foi feito

Pacote `app/src/main/assets/content/u5-devops-containers.json` no formato por conceitos, cobrindo as 4 lições da Unidade 5:

| Lição | Título | Conceitos | Aprender | Praticar | Prova | Total |
|---|---|---:|---:|---:|---:|---:|
| `u5l1` | CI/CD e infraestrutura como código | 5 | 10 | 10 | 10 | 30 |
| `u5l2` | Docker e Kubernetes | 6 | 12 | 12 | 7 | 31 |
| `u5l3` | Estratégias de implantação | 4 | 8 | 9 | 7 | 24 |
| `u5l4` | Observabilidade e DevSecOps | 5 | 10 | 10 | 6 | 26 |
| **Total** | | **20** | **40** | **41** | **30** | **111** |

- Questões oficiais em `content/provas/` apontando para `u5`: 0.

## 2. Cobertura do edital (`docs/EDITAL.md` e `docs/CONTENT_PLAN.md`)

- **u5l1:** integração contínua (CI) (`u5l1c1`), entrega contínua (CD) vs implantação contínua (`u5l1c2`), pipelines de build, teste e deploy (`u5l1c3`), infraestrutura como código (`u5l1c4`), automação de testes de regressão (`u5l1c5`).
- **u5l2:** containers e imagens (`u5l2c1`), Dockerfile (`u5l2c2`), cluster/nodes/pods (`u5l2c3`), Deployment e Service (`u5l2c4`), ConfigMap/Secret/PV/PVC (`u5l2c5`), orquestração e Rancher (`u5l2c6`).
- **u5l3:** zero-downtime e readiness/liveness (`u5l3c1`), blue/green deployment (`u5l3c2`), canary releases (`u5l3c3`), comparação entre estratégias (`u5l3c4`), mantendo rolling e feature flag apenas como distratores conforme `CONTENT_PLAN.md`.
- **u5l4:** observabilidade e logs estruturados (`u5l4c1`), métricas e monitoramento contínuo (`u5l4c2`), traces distribuídos (`u5l4c3`), DevSecOps e shift-left (`u5l4c4`), segurança em pipelines — SAST, DAST, SCA e secret scanning (`u5l4c5`). Ferramentas específicas de monitoramento ficam na U10l2.

## 3. Pontos de risco

- Sem citação de normas ou versões externas fora da tabela do guia.
- Conteúdo técnico conceitual estável (CI/CD, IaC, Docker, Kubernetes, Rancher, Blue/Green, Canary, logs/métricas/traces, DevSecOps).

## 4. O que o dono precisa conferir

- Revisar enunciados e alternativas das questões `source: "ia"`, marcando `reviewed: true` após validação.
- Conferir se o nível de cobrança de Kubernetes (Pods, Deployment, Service, ConfigMap, Secret, PVC) e Rancher está adequado ao esperado.
