# 📊 EAP — Estrutura Analítica do Projeto (FieldOps)

---

## 📌 Identificação

| Campo | Informação |
|---|---|
| **Projeto** | FieldOps — Plataforma Integrada Offline-First de Inspeções Técnicas em Campo (MVP P0) |
| **Gerente do projeto** | Joacir Peçanha Moreira Filho |
| **Orientador / Patrocinador** | Prof. Me. Deivison S. Takatu (UniSENAI-SP) |
| **Data** | 27/11/2026 |
| **Versão** | 1.0 |

---

## 🧩 Estrutura Analítica do Projeto

### 1. Representação Hierárquica (Estrutura Analítica)

```text
FIELDOPS — PLATAFORMA INTEGRADA OFFLINE-FIRST DE INSPEÇÕES TÉCNICAS EM CAMPO (MVP P0)
│
├── 1. GOVERNANÇA, ESCOPO E ARQUITETURA (SDD)
│   ├── 1.1 Termo de Abertura e Escopo Definido (TAP, P0/P1/P2 e 90 RNs)
│   ├── 1.2 Especificações Técnicas SDD e Contratos (SPEC-001..003, OpenAPI 3.2 e Schemas Zod)
│   ├── 1.3 Arquitetura e Modelo de Dados Documentados (Diagrama de Classes e DER)
│   └── 1.4 Backlog Estruturado e Governança GitHub (8 Épicos, 22 Tasks e Kanban)
│
├── 2. BACKEND API REST E PERSISTÊNCIA CENTRAL
│   ├── 2.1 Banco de Dados PostgreSQL 16 e Migrações Flyway (V1 a V6)
│   ├── 2.2 Módulo de Identidade, JWT e Controle RBAC (EP-01 / TASK-005)
│   ├── 2.3 API de Cadastros Mestres e QR Code Único (EP-02 / TASK-007)
│   ├── 2.4 API de Modelos Versionados e Agendamento com Snapshots (EP-03, EP-04 / TASK-009, TASK-011)
│   ├── 2.5 API de Sincronização em Lote Idempotente e Upload SHA-256 (EP-06 / TASK-018)
│   └── 2.6 API de Revisão, Aprovação/Reprovação e Auditoria (EP-07 / TASK-019)
│
├── 3. APLICATIVO MOBILE OFFLINE-FIRST (EXPO / REACT NATIVE)
│   ├── 3.1 Sessão Segura JWT, Secure Store e Rotas Protegidas (EP-01 / TASK-004)
│   ├── 3.2 Persistência Local SQLite e Motor de Sincronização Outbox (EP-05, EP-06 / TASK-001, TASK-002)
│   ├── 3.3 Listagem Offline, Detalhes e Checklist Dinâmico de 8 Tipos (EP-05 / TASK-003, TASK-013)
│   ├── 3.4 Scanner de QR Code, Ciclo de Vida e Geolocalização Pontual (EP-05 / TASK-014, TASK-015)
│   └── 3.5 Captura Fotográfica Local e Gestão de Não Conformidades (EP-05 / TASK-016, TASK-017)
│
├── 4. INTERFACE ADMINISTRATIVA WEB (ANGULAR)
│   ├── 4.1 Autenticação Web, Interceptors e Guards de Rota (EP-01 / TASK-006)
│   ├── 4.2 Telas de Cadastros Mestres — Usuários, Clientes, Locais e Ativos (EP-02 / TASK-008)
│   ├── 4.3 Construtor Visual de Modelos, Prévia e Agendamento (EP-03, EP-04 / TASK-010, TASK-012)
│   └── 4.4 Módulo de Revisão Técnica, Lightbox de Evidências e Dashboard (EP-07 / TASK-020, TASK-021)
│
└── 5. QUALIDADE, INFRAESTRUTURA EM NUVEM E RELEASE E2E
    ├── 5.1 Suítes de Testes Automatizados e Verificação Estática (342 Testes + Typecheck)
    ├── 5.2 Ambiente Conteinerizado Docker Compose e Seed de Demonstração Idempotente
    ├── 5.3 Infraestrutura AWS como Código via CloudFormation (EC2, RDS, S3 e Secrets Manager)
    └── 5.4 Release MVP Validado Ponta a Ponta e Documentação Final (EP-08 / TASK-022, AC-RELEASE)
```

### 2. Diagrama Visual da EAP

```mermaid
flowchart TD
    ROOT["0.0 FieldOps — Plataforma Offline-First de Inspeções Técnicas (MVP P0)"]

    E1["1.0 Governança, Escopo e Arquitetura (SDD)"]
    E2["2.0 Backend API REST e Persistência Central"]
    E3["3.0 Aplicativo Mobile Offline-First (Expo / React Native)"]
    E4["4.0 Interface Administrativa Web (Angular)"]
    E5["5.0 Qualidade, Infraestrutura em Nuvem e Release E2E"]

    ROOT --> E1
    ROOT --> E2
    ROOT --> E3
    ROOT --> E4
    ROOT --> E5

    E1 --> E1_1["1.1 TAP e Escopo Definido (P0/P1/P2 e 90 RNs)"]
    E1 --> E1_2["1.2 Specs SDD e Contratos (SPEC-001..003, OpenAPI 3.2, Zod)"]
    E1 --> E1_3["1.3 Arquitetura e Modelo de Dados (Classes e DER)"]
    E1 --> E1_4["1.4 Backlog e Governança GitHub (EP-01..08 e 22 Tasks)"]

    E2 --> E2_1["2.1 PostgreSQL 16 e Migrações Flyway (V1..V6)"]
    E2 --> E2_2["2.2 Identidade, JWT e RBAC (EP-01 / TASK-005)"]
    E2 --> E2_3["2.3 API Cadastros Mestres e QR Code (EP-02 / TASK-007)"]
    E2 --> E2_4["2.4 API Modelos e Agendamento (EP-03, EP-04 / TASK-009, 011)"]
    E2 --> E2_5["2.5 API Sync Idempotente e Upload SHA-256 (EP-06 / TASK-018)"]
    E2 --> E2_6["2.6 API Revisão e Auditoria (EP-07 / TASK-019)"]

    E3 --> E3_1["3.1 Sessão JWT e Rotas Protegidas (EP-01 / TASK-004)"]
    E3 --> E3_2["3.2 SQLite Local e Motor Outbox (EP-05, EP-06 / TASK-001, 002)"]
    E3 --> E3_3["3.3 Listagem Offline e Checklist 8 Tipos (EP-05 / TASK-003, 013)"]
    E3 --> E3_4["3.4 Scanner QR, Ciclo de Vida e GPS (EP-05 / TASK-014, 015)"]
    E3 --> E3_5["3.5 Fotos Locais e Não Conformidades (EP-05 / TASK-016, 017)"]

    E4 --> E4_1["4.1 Autenticação Web e Guards (EP-01 / TASK-006)"]
    E4 --> E4_2["4.2 Cadastros Mestres Web (EP-02 / TASK-008)"]
    E4 --> E4_3["4.3 Construtor de Modelos e Agendamento (EP-03, EP-04 / TASK-010, 012)"]
    E4 --> E4_4["4.4 Revisão, Lightbox e Dashboard (EP-07 / TASK-020, 021)"]

    E5 --> E5_1["5.1 Testes Automatizados e Typecheck (342 Testes)"]
    E5 --> E5_2["5.2 Docker Compose e Seed Idempotente"]
    E5 --> E5_3["5.3 IaC AWS CloudFormation (EC2, RDS, S3, Secrets)"]
    E5 --> E5_4["5.4 Release MVP E2E e Docs Finais (EP-08 / TASK-022)"]
```

---

## 📋 Dicionário da EAP

| Código | Elemento | Épico / Task SDD | Descrição |
|---|---|---|---|
| **1.0** | **Governança, Escopo e Arquitetura (SDD)** | **Base SDD** | Entregáveis de iniciação, definição de escopo, especificações técnicas, contratos de integração e gestão do projeto. |
| **1.1** | Termo de Abertura e Escopo Definido | Iniciação / Escopo | TAP formalizado, visão geral do produto, priorização P0/P1/P2 (`docs/funcionalidades.md`), catálogo das 90 Regras de Negócio (RN-001 a RN-090) e delimitação explícita do MVP de 16 semanas. |
| **1.2** | Especificações Técnicas SDD e Contratos | `SPEC-001`..`003` | Especificações estruturais versionadas (`SPEC-001` SQLite, `SPEC-002` OutboxEngine, `SPEC-003` Checklist Dinâmico), contrato OpenAPI 3.2 (`/v3/api-docs`), schemas Zod e blocos de aceitação (`AC-*`). |
| **1.3** | Arquitetura e Modelo de Dados Documentados | `docs/arquitetura.md` | Documentação da arquitetura distribuída (Backend, Web, Mobile e AWS), DER relacional (`docs/modelo-de-dados.md`) e Diagrama de Classes completo do domínio (`diagrama-de-classe-field-ops.png`). |
| **1.4** | Backlog Estruturado e Governança GitHub | `EP-01`..`EP-08` | Catálogo dos 8 épicos e 22 tarefas atômicas (`docs/project-backlog-cards.md`), quadro Kanban no GitHub Projects v2, fluxo de Pull Requests e definição formal de pronto (`docs/definition-of-done.md`). |
| **2.0** | **Backend API REST e Persistência Central** | **Backend (Java/Spring)** | Entregáveis do núcleo de servidor em Java 23/26 + Spring Boot 4.1.2 (139 arquivos `.java`), regras de negócio centralizadas e persistência transacional. |
| **2.1** | Banco de Dados PostgreSQL 16 e Migrações Flyway | `V1`..`V6` | Schema relacional completo versionado por seis migrações Flyway (`V1` a `V6`), abrangendo identidade, cadastros mestres, modelos versionados, inspeções, snapshots, outbox/sync e auditoria. |
| **2.2** | Módulo de Identidade, JWT e Controle RBAC | `EP-01` / `TASK-005` | Endpoints de login, refresh token com rotação, logout, controle de acesso por papéis (`ADMIN`, `SUPERVISOR`, `TECHNICIAN`), mascaramento de tokens em log e validação das RN-001 a RN-008 e RN-086 (`AC-AUTH`, `AC-SECURITY`). |
| **2.3** | API de Cadastros Mestres e QR Code Único | `EP-02` / `TASK-007` | CRUD paginado e com filtros de usuários, clientes, locais de inspeção e equipamentos com geração e validação de QR Code único e inativação lógica (RN-009 a RN-014, RN-088; `AC-USERS`, `AC-MASTER`). |
| **2.4** | API de Modelos Versionados e Agendamento com Snapshots | `EP-03`, `EP-04` / `TASK-009`, `TASK-011` | Gestão de rascunhos, seções, itens e publicação imutável de modelos de checklist (RN-015 a RN-023; `AC-TEMPLATE`), além de agendamento, atribuição ao técnico e geração de `InspectionItemSnapshot` (RN-024 a RN-031, RN-089; `AC-SCHEDULING`). |
| **2.5** | API de Sincronização em Lote Idempotente e Upload SHA-256 | `EP-06` / `TASK-018` | Endpoint de sincronização em lote orientado por UUID idempotente (`ALREADY_PROCESSED`), controle otimista via campo `version` com detecção de conflito `HTTP 409` e upload multipart de fotos com integridade SHA-256 (RN-067 a RN-078, RN-087; `AC-SYNC`). |
| **2.6** | API de Revisão, Aprovação/Reprovação e Auditoria | `EP-07` / `TASK-019` | Máquina de estados de revisão técnica, aprovação com proteção contra edição comum (RN-082), reprovação com motivo obrigatório, registro de `AuditEvent` e endpoints de indicadores (RN-079 a RN-086; `AC-REVIEW`, `AC-SECURITY`). |
| **3.0** | **Aplicativo Mobile Offline-First (Expo / React Native)** | **Mobile (Expo v57)** | Entregáveis do aplicativo de campo em Expo v57 + React Native + TypeScript (96 arquivos `.ts`/`.tsx`) com operação resiliente sem conectividade. |
| **3.1** | Sessão Segura JWT, Secure Store e Rotas Protegidas | `EP-01` / `TASK-004` | Fluxo de login mobile, armazenamento seguro de tokens no dispositivo (Secure Store), renovação automática de sessão e proteção de rotas por perfil (RN-001, RN-003, RN-007, RN-008; `AC-AUTH`, `AC-SECURITY`). |
| **3.2** | Persistência Local SQLite e Motor de Sincronização Outbox | `EP-05`, `EP-06` / `TASK-001`, `TASK-002` | Camada SQLite local com migrações, salvamento síncrono imediato, tela de status de sincronização e motor `OutboxEngine` com envio ordenado, retry controlado e idempotência por UUID (RN-041, RN-065 a RN-071; `AC-MOBILE-LIST`, `AC-SYNC`). |
| **3.3** | Listagem Offline, Detalhes e Checklist Dinâmico de 8 Tipos | `EP-05` / `TASK-003`, `TASK-013` | Tela inicial e listagem filtrável de inspeções atribuídas em modo offline, detalhes do ativo/agendamento e renderização dinâmica dos 8 tipos de resposta obrigatórios do MVP (RN-004, RN-016, RN-028, RN-035, RN-036; `AC-MOBILE-LIST`, `AC-CHECKLIST`). |
| **3.4** | Scanner de QR Code, Ciclo de Vida e Geolocalização Pontual | `EP-05` / `TASK-014`, `TASK-015` | Leitura de QR Code do equipamento com fallback manual e alerta de divergência, início/retomada de inspeção, captura pontual de GPS no início e na conclusão (RN-060, RN-061) e validação de itens obrigatórios antes da conclusão (`AC-QR`, `AC-START`, `AC-LOCATION`, `AC-COMPLETE`). |
| **3.5** | Captura Fotográfica Local e Gestão de Não Conformidades | `EP-05` / `TASK-016`, `TASK-017` | Captura e compressão local de fotografias JPEG com hash SHA-256 vinculadas a itens e registro estruturado de Não Conformidades com nível de criticidade (RN-038, RN-039, RN-045 a RN-058; `AC-EVIDENCE`, `AC-NONCONFORMITY`). |
| **4.0** | **Interface Administrativa Web (Angular)** | **Web Admin (Angular 20)** | Entregáveis da aplicação web administrativa em Angular 20.3 + TypeScript 5.9 (77 arquivos `.ts`) destinada a administradores e supervisores. |
| **4.1** | Autenticação Web, Interceptors e Guards de Rota | `EP-01` / `TASK-006` | Tela de login, interceptor HTTP para injeção e renovação de JWT, tratamento padronizado de erros e guards de rota por papel (`ADMIN`, `SUPERVISOR`) (RN-001, RN-003, RN-006, RN-007; `AC-AUTH`, `AC-SECURITY`). |
| **4.2** | Telas de Cadastros Mestres — Usuários, Clientes, Locais e Ativos | `EP-02` / `TASK-008` | Interfaces com pesquisa, paginação, filtros e inativação lógica para gestão de usuários, clientes, locais de inspeção e equipamentos com exibição/código QR único (RN-009 a RN-014, RN-088; `AC-USERS`, `AC-MASTER`). |
| **4.3** | Construtor Visual de Modelos, Prévia e Agendamento | `EP-03`, `EP-04` / `TASK-010`, `TASK-012` | Builder visual para seções, itens, obrigatoriedade, prévia e publicação de versões imutáveis de checklists, somado às telas de agendamento, atribuição de técnico e monitoramento de status (RN-015 a RN-031; `AC-TEMPLATE`, `AC-SCHEDULING`, `AC-ADMIN-MONITOR`). |
| **4.4** | Módulo de Revisão Técnica, Lightbox de Evidências e Dashboard | `EP-07` / `TASK-020`, `TASK-021` | Tela de revisão detalhada por seção/item, lightbox de fotografias autenticadas, consulta de GPS e NCs, fluxo de aprovação/reprovação com justificativa e dashboard operacional com indicadores gerenciais (RN-005, RN-079 a RN-085; `AC-REVIEW`, `AC-ADMIN-MONITOR`). |
| **5.0** | **Qualidade, Infraestrutura em Nuvem e Release E2E** | **Infra / QA / Release** | Entregáveis de garantia da qualidade, conteinerização, provisionamento em nuvem AWS e homologação ponta a ponta do MVP. |
| **5.1** | Suítes de Testes Automatizados e Verificação Estática | Quality Gates | 342 testes automatizados aprovados sem falhas (46 Backend JUnit/Spring, 174 Mobile Node Test Runner e 122 Web Karma/Jasmine), `tsc --noEmit` (zero erros) e build de produção Angular validado. |
| **5.2** | Ambiente Conteinerizado Docker Compose e Seed Idempotente | `docker-compose.yml` | Orquestração local com PostgreSQL 16, variáveis externalizadas (`.env.example`), massa de demonstração idempotente (`R__demo_seed_data.sql`), QR Codes demo e scripts `e2e-healthcheck` (Windows e Linux/macOS). |
| **5.3** | Infraestrutura AWS como Código via CloudFormation | `deploy/aws-ec2/` | Template `cloudformation-option1a.yaml` provisionando EC2 (`t3.small` + Caddy HTTPS), RDS PostgreSQL 16.15 privado (`db.t3.micro`), bucket S3 de artefatos, AWS Secrets Manager e grupos de segurança VPC. |
| **5.4** | Release MVP Validado Ponta a Ponta e Documentação Final | `EP-08` / `TASK-022` | Execução integral do roteiro `AC-RELEASE` em 19 etapas (`DemoSeedAndReleaseE2EIntegrationTest`), evidências consolidadas (`docs/evidencias-release-mvp.md`), `README.md` operacional e Relatório Final ABNT entregue. |

---

## 📑 Classificação dos Requisitos do Projeto (PMBOK / Aula 03)

Em alinhamento ao processo **5.2 Coletar os Requisitos** apresentado na Aula 03, os requisitos do projeto FieldOps estruturam-se nas seis categorias preconizadas pelo PMBOK:

| Classificação (PMBOK) | Aplicação no Projeto FieldOps | Principais Artefatos / Evidências |
|---|---|---|
| **1. Necessidades de Negócios** | Substituir formulários em papel e planilhas isoladas; eliminar retrabalho de transcrição; reduzir em mais de 90% o intervalo entre coleta em campo e revisão (de 24–72 h para imediato após sincronização); garantir trilha auditável. | TAP FieldOps; `docs/visao_geral.md`; `docs/objetivos.md` |
| **2. Requisitos das Partes Interessadas** | **Supervisores:** revisão ágil, lightbox de fotos e histórico confiável. **Técnicos de campo:** app simples, zero perda de dados offline e scanner rápido. **Admins de TI:** deploy via Docker/CloudFormation e RBAC. **Orientador/Banca:** aderência PMBOK, SDD e fluxo E2E. **Clientes finais:** laudos íntegros. | Matriz Poder × Interesse; `docs/criterios-de-avaliacao.md` |
| **3. Requisitos de Solução** | **Funcionais (P0):** autenticação JWT/RBAC, cadastros mestres, modelos versionados com 8 tipos de resposta, snapshot no agendamento, execução offline SQLite, Outbox UUID, GPS pontual, fotos SHA-256, NCs e revisão auditada. **Não funcionais:** segurança sem vazamento de tokens, contrato OpenAPI 3.2, resiliência offline e detecção de conflito `HTTP 409`. *(Itens P1 e P2 postergados.)* | `docs/funcionalidades.md`; `docs/regras-de-negocio.md` (RN-001..090); `SPEC-001`..`003` |
| **4. Requisitos de Transição** | Massa de dados de demonstração pré-carregada (`R__demo_seed_data.sql`) com 4 perfis padrão, 3 QR Codes físicos/digitais (`GD001`, `CP002`, `TR003`), guia de execução passo a passo e roteiro cronometrado de demonstração E2E em 19 passos. | `README.md`; `docs/roteiro-demonstracao-e2e.md`; `scripts/e2e-healthcheck.ps1` |
| **5. Requisitos de Projeto** | Governança Spec-Driven Development (SDD) com 22 tarefas atômicas e revisão via Pull Requests no GitHub; prazo de 16 semanas para o MVP (Programa 1); orçamento anual corporativo limitado a R$ 240.000,00 (R$ 224.767,50 alocados) e custo direto zero em licenças no MVP acadêmico; validação mobile prioritária em Android. | `docs/project-backlog-cards.md`; `docs/definition-of-done.md`; Relatório Final ABNT |
| **6. Requisitos de Qualidade** | 100% de aprovação nos 342 testes automatizados; zero erros de compilação/typecheck (`tsc` e Maven); zero registros duplicados em reenvio (`ALREADY_PROCESSED`); execução completa dos 19/19 passos `AC-RELEASE`; carga de seed < 10 s; zero segredos no Git e 100% de completude de campos obrigatórios antes da conclusão. | `docs/evidencias-release-mvp.md`; `docs/checklist-executivo.md`; `AuthControllerTest` / `DemoSeedAndReleaseE2EIntegrationTest` |

---

## ✅ Checklist de Validação da EAP

- [x] O projeto está representado no nível superior (`0.0 FieldOps — Plataforma Integrada Offline-First`)
- [x] As principais entregas foram identificadas (`1.0` a `5.0`, orientadas a resultados e produtos)
- [x] As entregas foram decompostas até o nível de pacotes de trabalho gerenciáveis (`1.1` a `5.4`)
- [x] Todos os 23 pacotes de trabalho foram definidos cobrindo os 8 épicos (`EP-01` a `EP-08`) e as 22 tarefas SDD (`TASK-001` a `TASK-022`)
- [x] Todos os elementos possuem codificação hierárquica única (`X.0` e `X.Y`)
- [x] A EAP representa entregas (substantivos/entregáveis), evitando lista de verbos de atividades
- [x] O escopo completo do MVP (100% Rule) foi contemplado e os requisitos classificados segundo o PMBOK
- [x] O Dicionário da EAP foi preenchido com rastreabilidade para RNs, ACs e tarefas SDD
- [x] A estrutura foi revisada e validada com a documentação oficial do repositório `field-ops`
