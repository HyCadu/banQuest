# Revisão técnica — U4: Web, APIs e arquitetura (`u4-web-apis-arquitetura`)

## 1. O que foi feito
- Pacote `app/src/main/assets/content/u4-web-apis-arquitetura.json` gerado no formato por conceitos (5 lições, 31 conceitos, 186 exercícios inéditos com `source: "ia"` e `reviewed: false`).
- Distribuição por lição:
  - `u4l1` (**HTML, CSS e JavaScript**): 6 conceitos, 36 exercícios (12 `aprender`, 12 `praticar`, 12 `prova`).
  - `u4l2` (**Frameworks front-end e Node.js**): 6 conceitos, 36 exercícios (12 `aprender`, 12 `praticar`, 12 `prova`).
  - `u4l3` (**Web services REST e XML**): 7 conceitos, 42 exercícios (14 `aprender`, 14 `praticar`, 14 `prova`).
  - `u4l4` (**Usabilidade e acessibilidade**): 5 conceitos, 30 exercícios (10 `aprender`, 10 `praticar`, 10 `prova`).
  - `u4l5` (**Arquitetura de software**): 7 conceitos, 42 exercícios (14 `aprender`, 14 `praticar`, 14 `prova`).
- Calibração de estilo e tópicos feita usando como referência (sem cópia) a apostila `OP-121NV-26` (seções 10, 11, 22 e 23) e o caderno `OP-125NV-26` (questões de REST, ambientes web e arquitetura).
- Questões oficiais de `u4` em `content/provas/*.json`:
  - 19 questões visíveis vinculadas ao respectivo `concept` (`u4lMcK`).
  - As 4 questões de SOAP/WSDL em `u4l3` (`fcc-dperr-2015-q47`, `fcc-teresina-2016-q22`, `fgv-banestes-2018-q76`, `fgv-banestes-2018-q78`) receberam a flag `fora_do_edital`, conforme previsto em `docs/CONTENT_PLAN.md` (o edital cobra REST e XML/XSD, sem SOAP).
  - `app/src/main/assets/provas/provas-anteriores.json` regenerado via `tools/build_provas.py`.

## 2. Cobertura do edital (Anexo IV, cargo 04)
- **Desenvolvimento web e mobile:** HTML5 semântico e formulários (`u4l1c1`), CSS3 seletores/especificidade/Box Model (`u4l1c2`), Bootstrap 5 e mobile-first (`u4l1c3`), JavaScript DOM/eventos/async (`u4l1c4`), JavaScript escopo/igualdade/arrays (`u4l1c5`), TypeScript (`u4l1c6`), React e React Native (`u4l2c1`), Angular e Vue.js (`u4l2c2`), Node.js (`u4l2c3`), Python e .NET na web (`u4l2c4`), servidores web e de aplicação (`u4l2c5`), internet/intranet/extranet/portais (`u4l2c6`).
- **APIs e XML:** REST/stateless/HATEOAS (`u4l3c1`), métodos HTTP, idempotência e status (`u4l3c2`), paginação, versionamento e OpenAPI (`u4l3c3`), autenticação/autorização e governança de APIs (`u4l3c4`), XML declaração/elementos/atributos/boa formação (`u4l3c5`), XML Schema XSD e comparação com JSON (`u4l3c6`), integração com serviços externos e APIs públicas (`u4l3c7`).
- **Usabilidade e acessibilidade:** Usabilidade e UX (`u4l4c1`), avaliação de usabilidade (`u4l4c2`), WCAG 2.1/2.2 POUR e níveis (`u4l4c3`), acessibilidade prática HTML/ARIA/contraste (`u4l4c4`), ABNT NBR 17225:2025 (`u4l4c5`).
- **Arquitetura de sistemas:** cliente-servidor, multicamadas e objetos distribuídos (`u4l5c1`), MVC e arquitetura hexagonal (`u4l5c2`), DDD (`u4l5c3`), SOA e microsserviços (`u4l5c4`), eventos, filas e mensageria (`u4l5c5`), cloud-native, API Gateway e Service Discovery (`u4l5c6`), padrões de resiliência (timeout, retry, circuit breaker) e integração com legados (`u4l5c7`).

## 3. Pontos de risco
- **ABNT NBR 17225:2025 e WCAG 2.2:** mantidas em nível conceitual e nos princípios compartilhados (perceptível, operável, compreensível, robusto, foco visível e tamanho de alvo), sem inventar numeração de requisitos.
- **SOAP/WSDL:** excluídos dos exercícios inéditos e marcados com `fora_do_edital` nas 4 questões oficiais antigas.

## 4. O que o dono precisa conferir
- Revisar tecnicamente as 186 questões inéditas para aprovação (`reviewed: true`).
- Conferir o vínculo de `concept` nas 19 questões oficiais visíveis de `u4` e a marcação `fora_do_edital` nas 4 questões de SOAP/WSDL.
