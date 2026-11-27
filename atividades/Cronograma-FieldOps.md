# 📅 Cronograma do Projeto — FieldOps (MVP P0)

Elaborado conforme os processos de **Gerenciamento do Tempo do Projeto (PMBOK 6.1 a 6.7)** apresentados na **Aula 04 — Planejamento do Projeto**, com base nos artefatos oficiais do repositório `field-ops`, na **EAP** e no **Termo de Abertura de Projeto (TAP)**.

---

## 📌 1. Identificação e Parâmetros do Cronograma (PMBOK 6.1)

| Parâmetro | Definição |
|---|---|
| **Projeto** | FieldOps — Plataforma Integrada Offline-First de Inspeções Técnicas em Campo |
| **Gerente do Projeto / Tech Lead** | Joacir Peçanha Moreira Filho |
| **Orientador / Patrocinador** | Prof. Me. Deivison S. Takatu (UniSENAI-e Prof. Me. Glauco Todesco (UniSENAI-SP)SP)  |
| **Horizonte do MVP (Programa 1 — P0)** | **16 semanas (80 dias úteis)** — `03/08/2026` a `20/11/2026` |
| **Total de Itens Planejados** | **60 itens** (**52 atividades** `A01`–`A52` + **8 marcos** `M01`–`M08`) |
| **Calendário Base** | Dias úteis (segunda a sexta-feira), 5 dias/semana (`S01` a `S16`) |
| **Unidade de Estimativa** | Duração em **dias úteis (`d`)** + esforço relativo ágil em **Story Points (`SP`)** |
| **Tipos de Dependência** | `TI` (Término → Início), `II` (Início → Início), `TT` (Término → Término) e `IT` (Início → Término, prevista na convenção PMBOK) |
| **Versão / Data da Linha de Base** | `1.0` — `27/11/2026` |

### 👥 Recursos e Responsáveis Alocados (PMBOK 6.4)

- **Joacir Peçanha (Tech Lead / Arquiteto / DevOps):** governança SDD, definição de contratos OpenAPI/Zod, EAP, Docker/AWS CloudFormation, revisão de PRs e homologação.
- **Prof. Deivison Takatu (Orientador / Patrocinador):** validação acadêmica do TAP, acompanhamento quinzenal de marcos e avaliação final da banca.
- **Frente Backend:** API REST Java 23/26 + Spring Boot 4.1.2, PostgreSQL 16, migrações Flyway (`V1`–`V6`), JWT/RBAC, sync idempotente e auditoria.
- **Frente Mobile:** aplicativo offline-first em Expo v57 + React Native + TypeScript, SQLite local, scanner QR, GPS, câmera/SHA-256 e `OutboxEngine`.
- **Frente Web Admin:** interface administrativa em Angular 20.3 + TypeScript, cadastros mestres, builder de templates, agendamento, revisão, lightbox e dashboard.
- **Frente QA / Auditor:** suítes automatizadas (JUnit, Node Test Runner, Karma/Jasmine), `tsc --noEmit`, `ng build` e validação E2E em 19 passos (`AC-RELEASE`).
- **Usuário Piloto:** validação funcional de fluxos de campo e revisão gerencial.

---

## 📋 2. Cronograma Detalhado de Atividades e Marcos (60 Itens — PMBOK 6.2 a 6.6)

### Fase 1 — Iniciação, Governança SDD e Arquitetura (`EAP 1.0` | Semanas S01–S03)

| ID | Tipo | EAP / Épico | Atividade / Marco | Predecessora (Tipo) | Duração | Esforço | Início | Término | Responsável |
|---|---|---|---|---|---:|---:|---|---|---|
| A01 | Atividade | EAP 1.1 | Diagnóstico do problema, entrevistas e levantamento inicial de necessidades | — | 3d | 3 SP | 03/08/2026 | 05/08/2026 | Joacir Peçanha (Tech Lead) |
| A02 | Atividade | EAP 1.1 | Elaboração e validação do Termo de Abertura do Projeto (TAP) | A01 (TI) | 2d | 2 SP | 06/08/2026 | 07/08/2026 | Joacir Peçanha / Prof. Deivison |
| A03 | Atividade | EAP 1.1 | Levantamento e catalogação das 90 Regras de Negócio (RN-001 a RN-090) | A01 (TI) | 3d | 3 SP | 06/08/2026 | 10/08/2026 | Joacir Peçanha (Tech Lead) |
| A04 | Atividade | EAP 1.1 | Classificação P0/P1/P2 e delimitação formal do escopo do MVP | A02 (TI), A03 (TI) | 2d | 2 SP | 11/08/2026 | 12/08/2026 | Joacir Peçanha / Usuário Piloto |
| A05 | Atividade | EAP 1.1 | Elaboração da EAP e do Dicionário da EAP (Níveis 1.0 a 5.0) | A04 (TI) | 2d | 2 SP | 13/08/2026 | 14/08/2026 | Joacir Peçanha (Tech Lead) |
| A06 | Atividade | EAP 1.3 | Definição da arquitetura distribuída, DER e Diagrama de Classes | A03 (TI) | 3d | 5 SP | 11/08/2026 | 13/08/2026 | Joacir Peçanha (Arquiteto) |
| A07 | Atividade | EAP 1.2 | Redação das especificações SDD (SPEC-001 SQLite, SPEC-002 Outbox, SPEC-003 Checklist) | A06 (TI) | 3d | 5 SP | 14/08/2026 | 18/08/2026 | Joacir Peçanha (Arquiteto) |
| A08 | Atividade | EAP 1.2 | Definição do contrato OpenAPI 3.2 (/v3/api-docs) e schemas compartilhados Zod | A07 (TI) | 2d | 3 SP | 19/08/2026 | 20/08/2026 | Joacir Peçanha (Arquiteto) |
| A09 | Atividade | EAP 1.4 | Estruturação do backlog SDD (8 épicos, 22 tasks) e quadro Kanban no GitHub Projects | A05 (TI), A08 (TI) | 1d | 2 SP | 21/08/2026 | 21/08/2026 | Joacir Peçanha (Tech Lead) |
| **M01** | **Marco** | EAP 1.0 | **Marco 1 — Linha de Base de Escopo, Arquitetura e Contratos SDD Aprovada** | A09 (TI) | **0d** | — | **21/08/2026** | **21/08/2026** | Joacir Peçanha / Prof. Glauco Todesco|

### Fase 2 — Fundação de Dados, Identidade (`EP-01`) e Cadastros Mestres (`EP-02`) (Semanas S04–S06)

| ID | Tipo | EAP / Épico | Atividade / Marco | Predecessora (Tipo) | Duração | Esforço | Início | Término | Responsável |
|---|---|---|---|---|---:|---:|---|---|---|
| A10 | Atividade | EAP 2.1 / EP-01 | Setup do monorepo, PostgreSQL 16 (Docker Compose) e migrações Flyway V1–V2 | M01 (TI) | 2d | 3 SP | 24/08/2026 | 25/08/2026 | Joacir Peçanha (DevOps/Tech Lead) |
| A11 | Atividade | EAP 2.2 / EP-01 | API de Autenticação JWT, Refresh Token com rotação e RBAC (TASK-005) | A10 (TI) | 4d | 5 SP | 26/08/2026 | 31/08/2026 | Frente Backend |
| A12 | Atividade | EAP 3.1 / EP-01 | Gerenciamento seguro de sessão JWT (Secure Store) e rotas protegidas no Mobile (TASK-004) | A10 (TI) | 3d | 5 SP | 26/08/2026 | 28/08/2026 | Frente Mobile |
| A13 | Atividade | EAP 4.1 / EP-01 | Autenticação, interceptors HTTP e guards de rota no Web Admin Angular (TASK-006) | A10 (TI) | 3d | 3 SP | 26/08/2026 | 28/08/2026 | Frente Web Admin |
| A14 | Atividade | EAP 5.1 / EP-01 | Testes de segurança, RBAC e mascaramento de logs (AuthControllerTest — 10 casos) | A11 (TI), A12 (TI), A13 (TI) | 2d | 3 SP | 01/09/2026 | 02/09/2026 | Frente QA / Auditor |
| **M02** | **Marco** | EAP 2.2 / EP-01 | **Marco 2 — Núcleo de Identidade, JWT e Controle RBAC Concluído (EP-01)** | A14 (TI) | **0d** | — | **02/09/2026** | **02/09/2026** | Joacir Peçanha (Tech Lead) |
| A15 | Atividade | EAP 2.3 / EP-02 | API REST paginada de Cadastros Mestres: usuários, clientes, locais e ativos (TASK-007) | M02 (TI) | 3d | 5 SP | 03/09/2026 | 07/09/2026 | Frente Backend |
| A16 | Atividade | EAP 4.2 / EP-02 | Telas Web Admin de gestão, filtros e inativação lógica de Cadastros Mestres (TASK-008) | A15 (TI) | 3d | 5 SP | 08/09/2026 | 10/09/2026 | Frente Web Admin |
| A17 | Atividade | EAP 2.3 / EP-02 | Unicidade de QR Code de equipamentos e suíte MasterDataIntegrationTest (7 casos) | A15 (TI) | 2d | 3 SP | 08/09/2026 | 09/09/2026 | Frente Backend / QA |
| A18 | Atividade | EAP 1.4 / EP-02 | Revisão de Pull Requests e homologação integrada de AC-USERS e AC-MASTER | A16 (TI), A17 (TI) | 1d | 2 SP | 11/09/2026 | 11/09/2026 | Joacir Peçanha (Tech Lead) |
| **M03** | **Marco** | EAP 2.3 / EP-02 | **Marco 3 — Cadastros Mestres e QR Code Único Concluídos (EP-02)** | A18 (TI) | **0d** | — | **11/09/2026** | **11/09/2026** | Joacir Peçanha (Tech Lead) |

### Fase 3 — Modelos de Inspeção (`EP-03`) e Agendamento com Snapshots (`EP-04`) (Semanas S07–S09)

| ID | Tipo | EAP / Épico | Atividade / Marco | Predecessora (Tipo) | Duração | Esforço | Início | Término | Responsável |
|---|---|---|---|---|---:|---:|---|---|---|
| A19 | Atividade | EAP 2.4 / EP-03 | Migração Flyway V3 e API de Modelos de Inspeção com versionamento imutável (TASK-009) | M03 (TI) | 4d | 8 SP | 14/09/2026 | 17/09/2026 | Frente Backend |
| A20 | Atividade | EAP 4.3 / EP-03 | Construtor visual de modelos (seções, itens, 8 tipos) e prévia de checklist Web (TASK-010) | A19 (TI) | 4d | 8 SP | 18/09/2026 | 23/09/2026 | Frente Web Admin |
| A21 | Atividade | EAP 5.1 / EP-03 | Testes TemplateLifecycleTest (6 casos) e validação de publicação imutável (AC-TEMPLATE) | A19 (TI), A20 (TT) | 2d | 3 SP | 22/09/2026 | 23/09/2026 | Frente QA / Auditor |
| A22 | Atividade | EAP 2.4 / EP-04 | Migração Flyway V4 e API de Agendamento, Atribuição e InspectionItemSnapshot (TASK-011) | A19 (TI) | 4d | 8 SP | 18/09/2026 | 23/09/2026 | Frente Backend |
| A23 | Atividade | EAP 4.3 / EP-04 | Telas Web de Agendamento, Atribuição ao técnico e cancelamento com motivo (TASK-012) | A22 (TI) | 3d | 5 SP | 24/09/2026 | 28/09/2026 | Frente Web Admin |
| A24 | Atividade | EAP 4.3 / EP-04 | Monitoramento de status e filtros operacionais de inspeções agendadas (TASK-012) | A23 (TI) | 2d | 3 SP | 29/09/2026 | 30/09/2026 | Frente Web Admin |
| A25 | Atividade | EAP 5.1 / EP-04 | Testes InspectionSchedulingTest (7 casos) e validação de snapshot imutável | A22 (TI) | 2d | 3 SP | 24/09/2026 | 25/09/2026 | Frente QA / Auditor |
| A26 | Atividade | EAP 1.2 / EP-04 | Validação de contratos OpenAPI entre Templates/Agendamento e clientes Web/Mobile | A21 (TI), A24 (TI), A25 (TI) | 1d | 2 SP | 01/10/2026 | 01/10/2026 | Joacir Peçanha (Arquiteto) |
| A27 | Atividade | EAP 1.4 / EP-04 | Homologação integrada de AC-TEMPLATE, AC-SCHEDULING e AC-ADMIN-MONITOR | A26 (TI) | 1d | 2 SP | 02/10/2026 | 02/10/2026 | Joacir Peçanha / Usuário Piloto |
| **M04** | **Marco** | EAP 2.4 / EP-03..04 | **Marco 4 — Modelos Versionados e Agendamento com Snapshots Concluídos (EP-03 e EP-04)** | A27 (TI) | **0d** | — | **02/10/2026** | **02/10/2026** | Joacir Peçanha (Tech Lead) |

### Fase 4 — Aplicativo Mobile Offline-First (`EP-05`) e Sincronização Outbox (`EP-06`) (Semanas S07–S12)

| ID | Tipo | EAP / Épico | Atividade / Marco | Predecessora (Tipo) | Duração | Esforço | Início | Término | Responsável |
|---|---|---|---|---|---:|---:|---|---|---|
| A28 | Atividade | EAP 3.2 / EP-05 | Implementação da camada SQLite local e migrações no Mobile (TASK-001) | M03 (TI) | 4d | 8 SP | 14/09/2026 | 17/09/2026 | Frente Mobile |
| A29 | Atividade | EAP 3.3 / EP-05 | Componentes dinâmicos do checklist para os 8 tipos de resposta obrigatórios (TASK-003) | A28 (TI) | 4d | 8 SP | 18/09/2026 | 23/09/2026 | Frente Mobile |
| A30 | Atividade | EAP 3.3 / EP-05 | Interface Mobile de listagem de inspeções atribuídas, filtros e detalhes offline (TASK-013) | A28 (TI) | 3d | 5 SP | 18/09/2026 | 22/09/2026 | Frente Mobile |
| A31 | Atividade | EAP 3.4 / EP-05 | Scanner de QR Code de equipamentos, alerta de divergência e entrada manual (TASK-014) | A30 (TI) | 3d | 5 SP | 23/09/2026 | 25/09/2026 | Frente Mobile |
| A32 | Atividade | EAP 3.4 / EP-05 | Ciclo de vida da inspeção: início, retomada, GPS pontual e validação obrigatória (TASK-015) | A29 (TI), A31 (TI) | 4d | 8 SP | 28/09/2026 | 01/10/2026 | Frente Mobile |
| A33 | Atividade | EAP 3.5 / EP-05 | Captura, compressão JPEG, hash SHA-256 e persistência local de fotografias (TASK-016) | A29 (TI) | 3d | 5 SP | 24/09/2026 | 28/09/2026 | Frente Mobile |
| A34 | Atividade | EAP 3.5 / EP-05 | Gestão e registro de Não Conformidades com criticidade no Mobile (TASK-017) | A32 (TI), A33 (TI) | 3d | 5 SP | 02/10/2026 | 06/10/2026 | Frente Mobile |
| A35 | Atividade | EAP 5.1 / EP-05 | Testes automatizados Mobile (SQLite, DynamicItemRenderer, QR, GPS, NCs — node --test) | A34 (TI), M04 (TI) | 2d | 3 SP | 07/10/2026 | 08/10/2026 | Frente QA / Mobile |
| **M05** | **Marco** | EAP 3.5 / EP-05 | **Marco 5 — Execução Completa de Inspeções Offline no Mobile Concluída (EP-05)** | A35 (TI) | **0d** | — | **08/10/2026** | **08/10/2026** | Joacir Peçanha (Tech Lead) |
| A36 | Atividade | EAP 3.2 / EP-06 | Implementação do motor OutboxEngine offline com UUID e persistência pós-fechamento (TASK-002) | A28 (TI), M04 (TI) | 4d | 8 SP | 05/10/2026 | 08/10/2026 | Frente Mobile |
| A37 | Atividade | EAP 2.5 / EP-06 | Migração Flyway V5, endpoint de sincronização em lote idempotente e conflito 409 (TASK-018) | A36 (TI) | 4d | 8 SP | 09/10/2026 | 14/10/2026 | Frente Backend |
| A38 | Atividade | EAP 3.2 / EP-06 | Integração Mobile Outbox x API REST, upload multipart SHA-256 e retry controlado (TASK-002 / TASK-018) | M05 (TI), A37 (TI) | 4d | 5 SP | 15/10/2026 | 20/10/2026 | Frente Mobile / Backend |
| A39 | Atividade | EAP 5.1 / EP-06 | Testes SyncBatchIntegrationTest (7 casos) e validação de idempotência ALREADY_PROCESSED | A38 (TI) | 3d | 5 SP | 21/10/2026 | 23/10/2026 | Frente QA / Auditor |
| **M06** | **Marco** | EAP 2.5 / EP-06 | **Marco 6 — Operação Offline e Sincronização Outbox Idempotente Concluídas (EP-06)** | A39 (TI) | **0d** | — | **23/10/2026** | **23/10/2026** | Joacir Peçanha (Tech Lead) |

### Fase 5 — Interface Web de Revisão, Auditoria e Dashboard (`EP-07`) (Semanas S13–S14)

| ID | Tipo | EAP / Épico | Atividade / Marco | Predecessora (Tipo) | Duração | Esforço | Início | Término | Responsável |
|---|---|---|---|---|---:|---:|---|---|---|
| A40 | Atividade | EAP 2.6 / EP-07 | Migração Flyway V6, máquina de estados de revisão, bloqueio RN-082 e AuditEvent (TASK-019) | M06 (TI) | 4d | 8 SP | 26/10/2026 | 29/10/2026 | Frente Backend |
| A41 | Atividade | EAP 4.4 / EP-07 | Interface Web de revisão técnica por seção/item, GPS e aprovação/reprovação (TASK-020) | A40 (TI) | 4d | 8 SP | 30/10/2026 | 04/11/2026 | Frente Web Admin |
| A42 | Atividade | EAP 4.4 / EP-07 | Lightbox de evidências fotográficas autenticadas e consulta de NCs na Web (TASK-020) | A41 (II) | 2d | 3 SP | 30/10/2026 | 02/11/2026 | Frente Web Admin |
| A43 | Atividade | EAP 4.4 / EP-07 | Dashboard operacional e métricas gerenciais (/api/v1/dashboard/metrics) (TASK-021) | A40 (TI) | 3d | 5 SP | 30/10/2026 | 03/11/2026 | Frente Backend / Web Admin |
| A44 | Atividade | EAP 5.1 / EP-07 | Testes InspectionReviewIntegrationTest (6 casos) e validação de auditoria e RBAC | A41 (TT), A43 (TT) | 2d | 3 SP | 03/11/2026 | 04/11/2026 | Frente QA / Auditor |
| A45 | Atividade | EAP 1.4 / EP-07 | Revisão de PRs Web/API e homologação integrada de AC-REVIEW e AC-ADMIN-MONITOR | A41 (TI), A42 (TI), A43 (TI), A44 (TI) | 2d | 3 SP | 05/11/2026 | 06/11/2026 | Joacir Peçanha / Usuário Piloto |
| **M07** | **Marco** | EAP 4.4 / EP-07 | **Marco 7 — Revisão Técnica Web, Auditoria e Dashboard Concluídos (EP-07)** | A45 (TI) | **0d** | — | **06/11/2026** | **06/11/2026** | Joacir Peçanha (Tech Lead) |

### Fase 6 — Infraestrutura AWS, Qualidade Integrada, Release E2E e Encerramento (`EP-08`) (Semanas S15–S16)

| ID | Tipo | EAP / Épico | Atividade / Marco | Predecessora (Tipo) | Duração | Esforço | Início | Término | Responsável |
|---|---|---|---|---|---:|---:|---|---|---|
| A46 | Atividade | EAP 5.2 / EP-08 | Criação do seed idempotente R__demo_seed_data.sql e QR Codes PNG 512x512 (TASK-022) | M07 (TI) | 2d | 3 SP | 09/11/2026 | 10/11/2026 | Frente Backend / Infra |
| A47 | Atividade | EAP 5.3 / EP-08 | Configuração Docker Compose (db-seed), healthchecks e template AWS CloudFormation Option 1A | A46 (II) | 3d | 5 SP | 09/11/2026 | 11/11/2026 | Joacir Peçanha (DevOps/Arquiteto) |
| A48 | Atividade | EAP 5.1 / EP-08 | Execução integral das suítes (46 Backend + 174 Mobile + 122 Web = 342 testes) e builds | A46 (TI), A47 (TI) | 2d | 3 SP | 12/11/2026 | 13/11/2026 | Frente QA / Auditor |
| A49 | Atividade | EAP 5.4 / EP-08 | Validação E2E automatizada DemoSeedAndReleaseE2EIntegrationTest (19 passos AC-RELEASE) | A48 (TI) | 2d | 5 SP | 16/11/2026 | 17/11/2026 | Frente QA / Tech Lead |
| A50 | Atividade | EAP 5.4 / EP-08 | Consolidação de docs/evidencias-release-mvp.md, limitações conhecidas e README.md | A49 (TI) | 1d | 2 SP | 18/11/2026 | 18/11/2026 | Joacir Peçanha (Tech Lead) |
| A51 | Atividade | EAP 5.4 / EP-08 | Redação e revisão final do Relatório ABNT e artefatos da disciplina | A49 (TI) | 2d | 3 SP | 18/11/2026 | 19/11/2026 | Joacir Peçanha (Tech Lead) |
| A52 | Atividade | EAP 5.4 / EP-08 | Roteiro cronometrado (roteiro-demonstracao-e2e.md) e apresentação final do MVP | A50 (TI), A51 (TI) | 1d | 2 SP | 20/11/2026 | 20/11/2026 | Joacir Peçanha / Prof. Glauco Todesco |
| **M08** | **Marco** | EAP 5.4 / EP-08 | **Marco 8 — Release MVP Homologado Ponta a Ponta e Encerramento do Projeto (EP-08)** | A52 (TI) | **0d** | — | **20/11/2026** | **20/11/2026** | Prof. Deivison Takatu / Banca |

---

## 🏁 3. Marcos do Projeto (Milestones — Duração Zero)

| Marco | Nome do Marco | Semana | Data Alvo | Critério de Verificação / Entregável Associado | Responsável pela Aprovação |
|---|---|---:|---|---|---|
| **M01** | Marco 1 — Linha de Base de Escopo, Arquitetura e Contratos SDD Aprovada | S03 | 21/08/2026 | TAP assinado, 90 RNs catalogadas, EAP definida, SPEC-001..003 e OpenAPI 3.2 publicados. | Joacir Peçanha / Prof. Glauco Todesco |
| **M02** | Marco 2 — Núcleo de Identidade, JWT e Controle RBAC Concluído (EP-01) | S05 | 02/09/2026 | Login/Refresh JWT funcionando em API, Web e Mobile; RBAC validado com 10 casos em `AuthControllerTest`. | Joacir Peçanha (Tech Lead) |
| **M03** | Marco 3 — Cadastros Mestres e QR Code Único Concluídos (EP-02) | S06 | 11/09/2026 | CRUD completo de usuários, clientes, locais e equipamentos com QR Code único (`AC-USERS`, `AC-MASTER`). | Joacir Peçanha (Tech Lead) |
| **M04** | Marco 4 — Modelos Versionados e Agendamento com Snapshots Concluídos (EP-03 e EP-04) | S09 | 02/10/2026 | Construtor de templates com versionamento imutável e agendamento com geração de `InspectionItemSnapshot`. | Joacir Peçanha (Tech Lead) |
| **M05** | Marco 5 — Execução Completa de Inspeções Offline no Mobile Concluída (EP-05) | S10 | 08/10/2026 | Checklist dinâmico de 8 tipos, QR scanner, GPS pontual, fotos SHA-256 e NCs persistidos em SQLite offline. | Joacir Peçanha (Tech Lead) |
| **M06** | Marco 6 — Operação Offline e Sincronização Outbox Idempotente Concluídas (EP-06) | S12 | 23/10/2026 | Fila `OutboxEngine` sincronizando em lote com idempotência `ALREADY_PROCESSED`, upload multipart e detecção `409`. | Joacir Peçanha (Tech Lead) |
| **M07** | Marco 7 — Revisão Técnica Web, Auditoria e Dashboard Concluídos (EP-07) | S14 | 06/11/2026 | Revisão Web com lightbox de evidências, aprovação/reprovação com motivo, `AuditEvent` e dashboard operacional. | Joacir Peçanha (Tech Lead) |
| **M08** | Marco 8 — Release MVP Homologado Ponta a Ponta e Encerramento do Projeto (EP-08) | S16 | 20/11/2026 | 342 testes aprovados, `AC-RELEASE` (19 passos) validado, stack AWS CloudFormation pronta e Relatório ABNT entregue. | Prof. Glauco Todesco / Banca |

---

## 📊 4. Visão Gráfica do Cronograma por Semanas (S01 a S16)

Legenda: `█` = execução da fase na semana | `◆` = marco concluído na semana | `·` = fora da janela da fase.

| Fase / Frente | S01 | S02 | S03 | S04 | S05 | S06 | S07 | S08 | S09 | S10 | S11 | S12 | S13 | S14 | S15 | S16 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Fase 1** — Iniciação e SDD (`M01`) | █ | █ | ◆ | · | · | · | · | · | · | · | · | · | · | · | · | · |
| **Fase 2** — Acesso e Mestres (`M02`, `M03`) | · | · | · | █ | ◆ | ◆ | · | · | · | · | · | · | · | · | · | · |
| **Fase 3** — Modelos e Agenda (`M04`) | · | · | · | · | · | · | █ | █ | ◆ | · | · | · | · | · | · | · |
| **Fase 4** — Mobile Offline e Sync (`M05`, `M06`) | · | · | · | · | · | · | █ | █ | █ | ◆ | █ | ◆ | · | · | · | · |
| **Fase 5** — Revisão Web e Dashboard (`M07`) | · | · | · | · | · | · | · | · | · | · | · | · | █ | ◆ | · | · |
| **Fase 6** — Infra AWS, E2E e Release (`M08`) | · | · | · | · | · | · | · | · | · | · | · | · | · | · | █ | ◆ |

---

## 🔗 5. Caminho Crítico e Diagrama de Dependências

O **Caminho Crítico** calculado na rede de precedências possui folga total igual a zero (`0d`) ao longo dos **80 dias úteis** (`03/08/2026` a `20/11/2026`), passando pelos seguintes nós críticos (39 itens):

` A01 -> A03 -> A06 -> A07 -> A08 -> A09 -> M01 -> A10 -> A11 -> A14 -> M02 -> A15 -> A16 -> A18 -> M03 -> A19 -> A22 -> A23 -> A24 -> A26 -> A27 -> M04 -> A36 -> A37 -> A38 -> A39 -> M06 -> A40 -> A41 -> A44 -> A45 -> M07 -> A46 -> A47 -> A48 -> A49 -> A51 -> A52 -> M08 `

```mermaid
flowchart LR
    M01["M01: Base SDD e OpenAPI (S03)"] --> A10["A10: Setup DB/Flyway (2d)"]
    A10 --> A11["A11: API Auth/RBAC (4d)"]
    A10 --> A12["A12: Mobile Auth (3d)"]
    A10 --> A13["A13: Web Auth (3d)"]
    A11 --> A14["A14: Testes Auth (2d)"]
    A12 --> A14
    A13 --> A14
    A14 --> M02["M02: EP-01 Concluido (S05)"]
    M02 --> A15["A15: API Mestres (3d)"]
    A15 --> A16["A16: Web Mestres (3d)"]
    A15 --> A17["A17: QR Code e Testes (2d)"]
    A16 --> A18["A18: Homolog. EP-02 (1d)"]
    A17 --> A18
    A18 --> M03["M03: EP-02 Concluido (S06)"]
    M03 --> A19["A19: API Templates (4d)"]
    A19 --> A22["A22: API Agendamento (4d)"]
    A22 --> A23["A23: Web Agendamento (3d)"]
    A23 --> A24["A24: Monitor Web (2d)"]
    A24 --> A26["A26: Contratos EP-03/04 (1d)"]
    A26 --> A27["A27: Homolog. EP-03/04 (1d)"]
    A27 --> M04["M04: EP-03/04 Concluido (S09)"]
    M03 --> A28["A28: Mobile SQLite (4d)"]
    A28 --> A29["A29: Checklist 8 Tipos (4d)"]
    A28 --> A30["A30: Lista Mobile (3d)"]
    A30 --> A31["A31: Scanner QR (3d)"]
    A29 --> A32["A32: Ciclo e GPS (4d)"]
    A31 --> A32
    A32 --> A34["A34: NCs Mobile (3d)"]
    A34 --> A35["A35: Testes Mobile (2d)"]
    M04 --> A35
    A35 --> M05["M05: EP-05 Concluido (S10)"]
    M04 --> A36["A36: OutboxEngine (4d)"]
    A36 --> A37["A37: API Sync Batch (4d)"]
    M05 --> A38["A38: Integracao Outbox (4d)"]
    A37 --> A38
    A38 --> A39["A39: Testes Sync (3d)"]
    A39 --> M06["M06: EP-06 Concluido (S12)"]
    M06 --> A40["A40: API Revisao/Audit (4d)"]
    A40 --> A41["A41: Web Revisao (4d)"]
    A41 --> A45["A45: Homolog. EP-07 (2d)"]
    A45 --> M07["M07: EP-07 Concluido (S14)"]
    M07 --> A46["A46: Seed e QRs (2d)"]
    A46 --> A48["A48: 342 Testes/Build (2d)"]
    A48 --> A49["A49: E2E 19 Passos (2d)"]
    A49 --> A51["A51: Relatorio ABNT (2d)"]
    A51 --> A52["A52: Apresentacao MVP (1d)"]
    A52 --> M08["M08: Release Final MVP (S16)"]
```

---

## 🛡️ 6. Controle do Cronograma (PMBOK 6.7) e Roadmap de Portfólio (12 Meses)

### Mecanismos de Acompanhamento e Controle
- **Quadro Kanban SDD (GitHub Projects v2):** rastreio diário das 22 tarefas (`Backlog Geral → Ready → In Progress → In Review → Done`) com vinculação obrigatória de Pull Requests.
- **Portões de Qualidade (*Quality Gates*):** nenhuma entrega muda para concluída sem passar nos testes automatizados (`mvnw test`, `node --test`, `test:ci`), `tsc --noEmit` e revisão humana do Tech Lead.
- **Paralelismo Controlado:** definição prévia do contrato OpenAPI 3.2 e schemas Zod em `M01` permitindo execução simultânea de Mobile (`EP-05`), Web (`EP-03`/`EP-04`) e Backend sem quebra de contrato.
- **Gestão de Mudanças na Linha de Base:** proteção explícita da janela de 16 semanas mantendo funcionalidades `P1` e `P2` fora do escopo do MVP.

### Visão de Portfólio Pós-MVP (Meses 5 a 12)
| Programa | Horizonte | Principais Entregas Planejadas |
|---|---|---|
| **Programa 1 — Núcleo Operacional MVP (P0)** | Meses 1 a 4 (`S01`–`S16`) | **Detalhado neste cronograma** (`EP-01` a `EP-08`, `TASK-001` a `TASK-022`, `AC-RELEASE`). |
| **Programa 2 — Eficiência e Experiência (P1)** | Meses 5 a 8 | Exportação PDF, dashboard analítico de SLA, notificações push, biometria, assinatura digital e resolução assistida de conflitos. |
| **Programa 3 — Escala Corporativa (P2)** | Meses 9 a 12 / Ano 2 | Portal do cliente (`CLIENT_VIEWER`), multi-tenancy isolado, S3 pré-assinado nativo, workers OS em background e integração ERP/IoT. |
