# Guia de Contribuição — FieldOps

Este guia estabelece as práticas obrigatórias para manter o código, a documentação e o histórico do projeto **FieldOps** organizados, rastreáveis e padronizados entre todas as frentes do monorepo (`backend/`, `web/`, `mobile/`, `docs/`, `base-conhecimento/`, `deploy/`, `docker/` e `scripts/`).

---

## 1. Governança SDD e Organização do Código

O **FieldOps** adota o modelo **Spec-Driven Development (SDD)** aliado à governança **Human-in-the-Loop** sob autoridade do Tech Lead (**Joacir Peçanha**).

### 1.1 Ciclo de Vida das Tarefas SDD
Toda alteração funcional deve percorrer as 4 fases definidas em `base-conhecimento/governance/sdd-framework.md`:

1. **Specify (`Planner Agent`):** lê os requisitos em `docs/`, cria ou atualiza `base-conhecimento/governance/specs/SPEC-XXX.md` e gera a tarefa atômica em `base-conhecimento/governance/tasks/backlog/TASK-XXX.md`.
2. **Approve (`Joacir Peçanha`):** valida requisitos, arquivos impactados e critérios de aceitação (`AC-*`), autorizando a execução ao mover a tarefa para `tasks/in-progress/`.
3. **Implement (`Coder Agent` / Desenvolvedor):** implementa exclusivamente o escopo da tarefa ativa (`TASK-XXX.md`), respeitando os arquivos declarados e os contratos definidos (`OpenAPI 3.2`, schemas `Zod` e migrações Flyway/SQLite).
4. **Verify & Handover (`Tester/Auditor` + `Joacir Peçanha`):** executa verificação estática de tipos, testes automatizados, auditoria de segredos e revisão do Pull Request; após o merge, move a tarefa para `tasks/completed/` (`DONE`).

### 1.2 Regras Arquiteturais Obrigatórias
- **Separação Modular no Monorepo:**
  - `backend/`: API REST em Java 23/26 + Spring Boot 4.1.2 + PostgreSQL 16 + Flyway (`V1`–`V6`).
  - `mobile/`: aplicativo offline-first em Expo v57 + React Native + TypeScript, estruturado em **Clean Architecture** (`src/domain/`, `src/application/`, `src/infrastructure/`, `src/features/`, `src/design-system/`).
  - `web/`: interface administrativa em Angular 20.3 + TypeScript 5.9.
- **Offline-First & Outbox Pattern (Mobile):** toda mutação em campo deve gravar **primeiro no SQLite** e registrar operação com UUID idempotente em `outbox_operations`, sem misturar estados de negócio (`RASCUNHO`..`APROVADA`) com estados de sincronização (`SINCRONIZADO`, `PENDENTE`, `SINCRONIZANDO`, `ERRO`, `CONFLITO`).
- **Contratos Blindados:** nenhuma mudança em endpoints da API, DTOs, schemas `Zod` ou DDL (PostgreSQL/SQLite) pode ser feita sem especificação prévia e aprovação explícita do Tech Lead.
- **Sigilo e Segurança (DoD 18.1):** nunca commitar arquivos `.env` reais, chaves privadas, tokens JWT/AWS/GitHub ou logs com dados sensíveis. Utilize `.env.example` e **AWS Secrets Manager**.
- **Uma Tarefa por Vez:** trabalhe em uma única `TASK-XXX` ativa por branch para manter diffs enxutos e revisáveis.

---

## 2. Padrão de Nomenclatura das Branches

No FieldOps, o desenvolvimento ocorre **sempre em branches derivadas**, sendo **estritamente proibido** abrir Pull Request direto ou realizar alterações produtivas diretamente a partir de branches protegidas.

### 2.1 Branches Protegidas e Branch Base
- **Branches protegidas (bloqueadas pelo `pr_prepare.py`):** `main`, `master`, `develop` e `release/*`.
- **Branch base padrão de integração:** `develop` (`origin/develop`), com fallback automático para `main` caso `origin/develop` não exista no repositório.

### 2.2 Formato Obrigatório
```text
<tipo>/task-<NNN>-<descricao-curta-kebab-case>
```
*(Para ajustes pontuais sem tarefa SDD associada: `<tipo>/<descricao-curta-kebab-case>`.)*

| Prefixo (`<tipo>`) | Finalidade | Exemplo Válido no FieldOps |
|---|---|---|
| `feature/` | Nova funcionalidade prevista em `TASK-XXX` | `feature/task-016-mobile-evidence-camera-capture` |
| `fix/` | Correção de defeito ou regressão | `fix/task-018-outbox-retry-duplicate-photo` |
| `refactor/` | Refatoração estrutural sem mudança de comportamento | `refactor/task-015-cleanup-location-service` |
| `docs/` | Documentação funcional, SDD, guias ou `README.md` | `docs/task-022-update-e2e-release-guide` |
| `test/` | Adição ou correção exclusiva de testes | `test/task-019-review-state-machine-cases` |
| `chore/` | Dependências, scripts Docker/AWS, CI/CD ou manutenção | `chore/update-cloudformation-secrets-config` |
| `hotfix/` | Correção emergencial sobre `main` (produção) | `hotfix/jwt-refresh-token-expiration` |

### 2.3 Regras de Padronização e Rastreabilidade
1. Use apenas **caracteres ASCII minúsculos**, números e hífens (`kebab-case`); evite acentos, cedilha (`ç`), espaços ou sublinhados (`_`).
2. Inclua `task-<NNN>` em **letras minúsculas** (ou `TASK-<NNN>`) logo após o prefixo: o script `run_quality_gate.py` busca o padrão `TASK-(\d+)` no nome da branch (ou nos últimos 5 commits) para validar automaticamente a existência do arquivo correspondente em `base-conhecimento/governance/tasks/`.
3. Confira a grafia do identificador antes de criar a branch.
   - ✅ Correto: `feature/task-013-mobile-inspection-list-details`
   - ❌ Evitar: `feature/taks-013-interface-mobile-inspeçoes` *(erro de digitação em `taks` quebra a rastreabilidade SDD e o uso de `ç` viola o padrão ASCII)*
   - ❌ Evitar: `feat-sync` *(sem separador `/` e sem contexto de task)*

---

## 3. Padrão de Mensagens de Commits

Todas as mensagens de commit devem seguir **Conventional Commits**, mantendo histórico legível, auditável e compatível com a geração automática de títulos e listas de commits pela automação `pr-prepare`.

### 3.1 Formato Padrão
```text
<tipo>(<escopo>): [TASK-XXX] <descrição concisa no imperativo>
```
- **Limite do título:** máximo de **72 caracteres**.
- **Idioma e modo verbal:** use o **imperativo** (ex.: `implement outbox retry`, `adiciona validação SHA-256`) descrevendo *o que* o commit faz.
- **Escopo recomendado (`<escopo>`):** `backend`, `mobile`, `web`, `infra`, `docs`, `governance`, `auth`, `sync`, `templates`, `review`.

### 3.2 Tipos Permitidos
| Tipo | Quando Usar | Exemplo |
|---|---|---|
| `feat` | Nova funcionalidade de negócio ou módulo | `feat(mobile): TASK-002 implement idempotent outbox engine` |
| `fix` | Correção de bug em produção ou desenvolvimento | `fix(backend): TASK-018 handle HTTP 409 conflict on approved inspection` |
| `refactor` | Reestruturação de código sem alterar comportamento | `refactor(web): simplify evidence lightbox state handling` |
| `docs` | Atualização de `docs/`, `README.md` ou arquivos SDD (`TASK-XXX.md`) | `docs(governance): TASK-022 record MVP release evidences` |
| `test` | Criação ou ajuste de suítes automatizadas | `test(backend): TASK-019 add inspection review integration cases` |
| `chore` | Docker, CloudFormation, scripts, configs ou build | `chore(infra): add e2e-healthcheck reset seed flag` |

### 3.3 Boas Práticas e Contraexemplos
- **Commits atômicos:** não misture alterações de refatoração não relacionada com uma nova funcionalidade no mesmo commit.
- **Padronização estrita do tipo:** utilize exatamente `docs:` (nunca abreviações como `doc:` ou erros como `dock:`).
  - ✅ Correto: `docs(governance): move TASK-018 to completed`
  - ❌ Evitar: `dock: task-018 move to complete` ou `ajustes diversos`

---

## 4. Roteamento de Mudanças (*Change Routing*)

O roteamento de mudanças define **onde** cada alteração deve ocorrer, **quais validações técnicas** são disparadas por diretório afetado e **quem** precisa aprovar mudanças críticas.

### 4.1 Roteamento por Diretório e Módulo Impactado

| Diretório / Caminho Alterado | Escopo / Responsabilidade | Validações Obrigatórias Antes do PR | Aprovação Exigida |
|---|---|---|---|
| `backend/` | API REST Spring Boot, entidades, regras `RN-001`–`RN-090`, migrações Flyway (`V1`–`V6`), seed `R__demo_seed_data.sql` | `.\backend\mvnw.cmd -f backend\pom.xml test` (46 casos / 8 suítes) + validação do `/v3/api-docs` | Tech Lead (obrigatória em mudança de schema SQL ou contrato OpenAPI) |
| `mobile/` | App Expo v57, SQLite, Outbox, checklist dinâmico, câmera, QR, GPS | `npx tsc --noEmit` (0 erros) + `npm --prefix mobile test` (174 testes) + checagem de `mobile/app.json` | Tech Lead (obrigatória em mudança de SQLite DDL, Outbox ou novas libs) |
| `web/` | Interface Admin Angular 20, guards, builder, agendamento, revisão e dashboard | `npm --prefix web run typecheck` + `npm --prefix web run test:ci` (122 testes) + `npm --prefix web run build` | Tech Lead (revisão de rotas, RBAC e consumo de contrato) |
| `base-conhecimento/governance/` | Especificações (`specs/SPEC-XXX.md`), tarefas (`backlog/`, `in-progress/`, `completed/`) e guias | Conferência contra `spec-template.md`, `task-template.md` e `review-template.md` | **Joacir Peçanha** (transição de status e aprovação de specs) |
| `docs/` | Regras de negócio, critérios de aceitação, DoD, evidências e roteiro E2E | Consistência entre `regras-de-negocio.md`, `criterios-de-avaliacao.md` e implementação | Tech Lead |
| `deploy/`, `docker/`, `scripts/` | `docker-compose.yml`, `.env.example`, `cloudformation-option1a.yaml`, `e2e-healthcheck.*` | Execução do `e2e-healthcheck.ps1` / `.sh`, auditoria de segredos e regras AWS (`AGENTS.md`) | Tech Lead (obrigatória para alterações de infraestrutura e segredos) |
| `.agents/skills/` | Automações do workspace (`pr-prepare`, `pr-draft`) | Teste dos scripts Python (`run_quality_gate.py`, `pr_prepare.py`) sem regressão de segurança | Tech Lead |

### 4.2 Roteamento de Integração entre Branches
```text
feature/* | fix/* | refactor/* | docs/* | test/* | chore/*
                          │
                          ▼  (Pull Request validado via pr-prepare)
                       develop
                          │
                          ▼  (Estabilização / Release E2E AC-RELEASE)
                      release/*
                          │
                          ▼  (Homologação final e entrega)
                        main
```
- Correções emergenciais em `main` seguem `hotfix/*` → `main` com posterior **back-merge** obrigatório para `develop`.

### 4.3 Regra de Escopo Fechado (SDD)
Antes de alterar qualquer arquivo fora do previsto, verifique a seção **Arquivos Impactados** do `TASK-XXX.md` ativo. Alterações cruzadas (ex.: ajuste de contrato no `backend/` exigido por uma tela em `web/` ou `mobile/`) devem atualizar primeiro o contrato OpenAPI/Zod e serem registradas explicitamente na descrição do PR.

---

## 5. Fluxo de Pull Requests e Revisão com a Automação `pr-prepare`

O FieldOps possui uma automação dedicada em `.agents/skills/pr-prepare/` para padronizar a validação técnica, a construção do texto do PR e a publicação idempotente no GitHub via **GitHub CLI (`gh`)**.

### 5.1 Visão Geral do Fluxo
```mermaid
flowchart TD
    A["1. Desenvolvimento em branch de trabalho"] --> B["2. Acionar pr-prepare e checar branch protegida"]
    B --> C["3. Validar alinhamento com origin/develop ou origin/main"]
    C --> D["4. Executar run_quality_gate.py"]
    D --> E{"Status APROVADO?"}
    E -- "Nao" --> F["Corrigir tipos, testes ou segredos"]
    F --> D
    E -- "Sim" --> G["5. Gerar Titulo + Descricao via template.md"]
    G --> H{"6. Aprovacao Humana: Joacir Pecanha"}
    H -- "Ajustes" --> G
    H -- "Sim" --> I["7. Executar pr_prepare.py idempotente"]
    I --> J["8. Revisao tecnica, DoD e Merge"]
    J --> K["9. Mover TASK-XXX para tasks/completed e Kanban Done"]
```

### 5.2 Pré-requisitos do Ambiente
- **GitHub CLI (`gh`)** instalado e autenticado (`gh auth status` válido).
- Credenciais locais do Git configuradas para `git push`.
- Working tree limpa ou com todas as alterações desejadas devidamente commitadas (a automação **nunca** cria commits automaticamente e alerta caso existam arquivos unstaged/staged pendentes).
- Branch atual **não** pode ser `main`, `master`, `develop` ou `release/*`.

### 5.3 Passo a Passo do Fluxo `pr-prepare`

#### Etapa 1 — Coleta de Contexto Git, Alinhamento e Quality Gate
1. Confirme a branch atual e a ausência de pendências locais:
   ```bash
   git branch --show-current
   git status --porcelain
   ```
2. Identifique a branch de destino (`develop` se `origin/develop` existir; caso contrário `main`) e valide alinhamento e risco de conflito sem alterar a árvore de trabalho:
   ```bash
   git fetch origin <branch_destino> --quiet
   git rev-list --count HEAD..origin/<branch_destino>
   git merge-tree --write-tree HEAD origin/<branch_destino>
   ```
   - Se `commits_behind > 0` e houver risco de conflito (`CONFLICT`), sincronize via `git merge origin/<branch_destino>` (ou `rebase`) e reexecute os testes antes de abrir o PR.
3. Inspecione commits e diffs exclusivos da branch (`git log origin/<branch_destino>..HEAD --oneline` e `git diff --stat origin/<branch_destino>..HEAD`).
4. Execute o **Quality Gate pré-PR** exportando o resumo em Markdown:
   ```bash
   python .agents/skills/pr-prepare/scripts/run_quality_gate.py --export-summary .quality_gate_summary.md
   ```
   O script `run_quality_gate.py` executa **5 validadores** (além de arquivos extras com `--require-evidence` e modo `--strict` que falha em dependências ausentes):
   - **TypeScript Typecheck:** roda `npx tsc --noEmit` em `mobile/` (meta: 0 erros).
   - **Testes Automatizados:** executa `npm test -- --watchAll=false` em `mobile/` (ou `pytest` se configurado em `backend/`). *(Quando houver alterações em `backend/` ou `web/`, execute também `mvnw test` e `npm --prefix web run typecheck && npm --prefix web run test:ci && npm --prefix web run build`.)*
   - **Auditoria de Segredos (DoD 18.1):** varre arquivos alterados em busca de chaves privadas, tokens GitHub/AWS/GCP/Atlassian, senhas hardcoded e arquivos `.env` reais commitados.
   - **Configuração Mobile (`mobile/app.json`):** valida sintaxe JSON e campos obrigatórios (`expo.name`, `expo.slug`, `expo.version`).
   - **Rastreabilidade SDD:** extrai `TASK-XXX` da branch ou dos últimos commits e verifica sua existência em `base-conhecimento/governance/tasks/`.
   - O status final deve ser **`[APROVADO]`** antes de prosseguir.

#### Etapa 2 — Formulação do Título e Descrição (`template.md`)
- **Título do PR:** segue Conventional Commits com no máximo **72 caracteres** e o ID da tarefa SDD quando aplicável (ex.: `feat(mobile): TASK-002 implement outbox pattern engine`).
- **Descrição:** segue estritamente `.agents/skills/pr-prepare/template.md` (ou, para gerar rascunhos locais sem publicar no GitHub, utilize `.agents/skills/pr-draft/SKILL.md`), contendo:
  1. `## 📌 Resumo` (2 a 3 frases sobre propósito e problema resolvido);
  2. `## 🎯 Rastreabilidade e Governança (SDD)` (links para `TASK-XXX`, `SPEC-XXX`, módulo e tipo);
  3. `## 🛠️ Alterações Realizadas` (tópicos técnicos concisos);
  4. `## 📜 Commits da Branch` (lista dos commits incluídos);
  5. `## 🛡️ Quality Gate & Validações Técnicas` (tabela gerada em `.quality_gate_summary.md`);
  6. `## 🧪 Como Testar e Validar` (passo a passo reproduzível pelo revisor);
  7. `## ✅ Checklist de Definition of Done (DoD)` (conformidade arquitetural, `tsc`, testes, segurança, Offline-First/Outbox e docs SDD).

#### Etapa 3 — Validação Humana Obrigatória (*Human-in-the-Loop*)
Antes de qualquer push ou chamada à API do GitHub, a automação apresenta uma prévia completa contendo:
- Branch de origem e branch de destino;
- Status de alinhamento com a base remota (commits atrás e eventuais arquivos em conflito);
- Revisores propostos (`--reviewers`);
- Título e descrição completos com a tabela do Quality Gate.

**Regra:** o push e a criação/edição no GitHub só acontecem após aprovação explícita de **Joacir Peçanha**.

#### Etapa 4 — Publicação Segura e Idempotente (`pr_prepare.py`)
Após a aprovação humana, a descrição é salva em `.pr_description.md` e executa-se:
```bash
python .agents/skills/pr-prepare/scripts/pr_prepare.py \
  --title "<TITULO_GERADO>" \
  --description-file .pr_description.md \
  --destination "<BRANCH_DESTINO>" \
  --skip-fetch \
  [--reviewers joacir-pecanha] \
  [--draft] \
  [--abort-on-conflict]
```
O `pr_prepare.py` garante:
1. Validação do `gh auth status` e bloqueio de branches protegidas;
2. Checagem de alinhamento com a base remota (abortando caso `--abort-on-conflict` seja passado e haja conflito);
3. Push seguro via `git push -u origin <branch_atual>`;
4. **Idempotência no GitHub:** consulta `gh pr list --head <branch> --state open`; se já houver PR aberto, atualiza título, corpo, base e revisores via `gh pr edit`; caso contrário, cria um novo via `gh pr create` e retorna a URL clicável do PR;
5. Limpeza dos arquivos temporários (`.pr_description.md` e `.quality_gate_summary.md`).

### 5.4 Revisão Técnica, Critérios de Bloqueio e Pós-Merge
- **Checklist do Revisor (`review-template.md` + `docs/definition-of-done.md`):**
  - **Geral (§18.1):** critérios de aceitação testados, zero segredos/logs sensíveis, lint/typecheck limpos, OpenAPI e docs atualizados.
  - **Mobile (§18.2):** funcionamento offline preservado, gravação em SQLite antes de `outbox_operations`, tratamento de recusa de permissão, proteção de rotas via `SecureStore`.
  - **Web Admin (§18.3):** guards por papel (`ADMIN`/`SUPERVISOR`), paginação, confirmação para ações críticas e tratamento de erros `401`, `403`, `404`, `409` e `422`.
  - **Backend API (§18.4):** DTO separado de entidade, validação de entrada, autorização RBAC, migrações Flyway, idempotência de sincronização (`ALREADY_PROCESSED`) e auditoria (`AuditEvent`).
- **Severidade de Defeitos (`docs/definition-of-done.md` §18.7):** defeitos **Críticos** (perda de dados, falha de segurança, duplicidade grave) ou **Altos** (funcionalidade P0 indisponível) bloqueiam o merge do PR.
- **Pós-Merge:**
  1. Mover o arquivo da tarefa de `base-conhecimento/governance/tasks/in-progress/` para `completed/` com status `DONE` e evidências preenchidas;
  2. Atualizar o card correspondente no quadro Kanban do **GitHub Projects** para **Done**;
  3. Remover a branch de feature após o merge.

---

## 6. Checklist Rápido do Contribuidor

- [ ] Existe uma `TASK-XXX` aprovada em `in-progress/` (e `SPEC-XXX` vinculada, se feature)?
- [ ] Estou trabalhando em uma branch não protegida seguindo `<tipo>/task-<NNN>-<descricao>`?
- [ ] Todos os commits seguem Conventional Commits (`feat|fix|refactor|docs|test|chore`) com até 72 caracteres?
- [ ] As mudanças respeitam o roteamento por módulo e não quebram contratos OpenAPI/Zod/SQLite sem aprovação?
- [ ] As validações do módulo (`mvnw test`, `tsc --noEmit`, `npm test`, `ng build`) e o `run_quality_gate.py` retornaram `[APROVADO]`?
- [ ] A prévia do PR (`template.md`) foi revisada e aprovada por **Joacir Peçanha** antes de executar o `pr_prepare.py`?
