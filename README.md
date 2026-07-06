# 🛁✂️ Baths & Trims

Sistema de gestão para uma clínica/spa de banhos e tosquias. Permite registar clientes e animais, marcar e gerir agendamentos (criar, reagendar, cancelar, marcar não-comparência, atender), faturar serviços prestados e consultar histórico.

O processo de negócio é **modelado em Camunda BPMN em vez de codificado**: 5 diagramas orquestram criação, ciclo de vida (Atender / Cancelar / Não compareceu / Reagendar) e faturação; as regras de ordenação de serviços vivem em **DMN**; a concorrência entre marcações é resolvida com **reservas temporárias com TTL**; e o tratamento de erros distingue **falha técnica** (dispara `boundary event` de notificação) de **conflito de negócio** (devolve o utilizador à selecção com o trabalho preservado). Stack: Node/Express + Prisma + PostgreSQL no backend, React no frontend, Camunda 7 como motor BPM.

## Equipa

| Nome | Papel Scrum | GitHub |
| --- | --- | --- |
| Ariadna Matyukhina | Scrum Master · Análise Funcional / QA | [@Ariadna-MA](https://github.com/Ariadna-MA) |
| Gonçalo Rodrigues | DevOps Engineer | [@Goncalo-Dias-Rodrigues](https://github.com/Goncalo-Dias-Rodrigues) |
| Miguel Silva | Tech Lead | [@mik3si7va](https://github.com/mik3si7va) |
| Catarina Casanova | Product Owner | [@ccasanovaa](https://github.com/ccasanovaa) |

> Repositório original da equipa: [github.com/mik3si7va/baths](https://github.com/mik3si7va/baths)

## 🧩 A minha contribuição

Contribuí como **Scrum Master, Analista Funcional e responsável por QA**. As secções abaixo listam o que foi da minha responsabilidade, com ligações directas ao código.

### Modelação de processos (BPMN)

Modelação de **5 diagramas** em Camunda Modeler, cobrindo criação, ciclo de vida e subprocessos partilhados:

**[agendamento.bpmn](camunda/workflows/agendamento.bpmn)** — fluxo completo de criação: selecção de porte, resolução de cliente (registado / não registado), sub-processos partilhados de serviços e opções, criação do agendamento.

![agendamento.bpmn](docs/images/agendamento.png)

**[gestao_agendamento.bpmn](camunda/workflows/gestao_agendamento.bpmn)** — ciclo de vida pós-criação com 4 caminhos: **Atender** (check-in → check-out → faturar → pagar), **Cancelar**, **Não compareceu**, **Reagendar**.

![gestao_agendamento.bpmn](docs/images/gestao_agendamento.png)

**[sub_preparar_servicos.bpmn](camunda/workflows/sub_preparar_servicos.bpmn)** — subprocesso partilhado por criação e reagendamento — funcionário adiciona/remove serviços, sistema calcula duração e valor total.

![sub_preparar_servicos.bpmn](docs/images/sub_preparar_servicos.png)

**[sub_gerar_selecionar_opcao.bpmn](camunda/workflows/sub_gerar_selecionar_opcao.bpmn)** — subprocesso partilhado que gera até 4 opções de agendamento (funcionário/sala/hora), ordena por DMN, o funcionário selecciona, o sistema cria reservas temporárias e valida disponibilidade.

![sub_gerar_selecionar_opcao.bpmn](docs/images/sub_gerar_selecionar_opcao.png)

**[sub_faturar_servicos.bpmn](camunda/workflows/sub_faturar_servicos.bpmn)** — subprocesso partilhado que permite ao funcionário rever/alterar os serviços prestados antes de emitir fatura.

![sub_faturar_servicos.bpmn](docs/images/sub_faturar_servicos.png)

Cada `serviceTask` crítica tem um `boundaryEvent` de **Falha técnica** que dispara notificação e termina o processo de forma controlada — separação explícita entre falha técnica (retry / notificar) e conflito de negócio (recuperação via gateway).

### Regras de decisão (DMN)

[**ordenar_servicos.dmn**](camunda/workflows/ordenar_servicos.dmn) — regra declarativa de ordenação dos serviços dentro de um agendamento. Aceita 4 inputs boolean (combinações banho / tosquia completa / tosquia higiénica / aparar), devolve string com a ordem canónica. **Hit policy UNIQUE** — exactamente uma das 7 regras corresponde a cada combinação; a regra 7 (todos os inputs `false`) devolve string vazia e o worker interpreta como "sem reordenação".

![ordenar_servicos.dmn](docs/images/ordenar_servicos.png)

### Decisões de design — padrão "X porque Y, alternativa Z"

- **TTL de 5 min nas reservas temporárias** ([reservas.js:15](camunda/workers/services/reservas.js#L15)) — se o processo Camunda crashar ou o utilizador abandonar a interface, os slots libertam-se sozinhos via filtro `expiresAt > agora`. Alternativa: cleanup manual → risco de slots reféns de processos órfãos.
- **Preço congelado no momento da marcação** ([schema.prisma:204-205](backend/prisma/schema.prisma#L204)) — `AgendamentoServico` guarda `precoNoMomento` e `duracaoNoMomento`. Reagendamento e fatura reaproveitam. Protege o cliente contra aumentos entre marcação e atendimento; mantém auditabilidade.
- **Atomicidade Agendamento + AgendamentoServico** ([agendamentos.js:138](camunda/workers/services/agendamentos.js#L138)) — o worker `criar-agendamento-completo` cria o agendamento e as linhas de serviço numa única transação Prisma. Se qualquer inserção falhar, rollback total — nunca há agendamento sem serviços associados na BD.
- **Cliente e Animal criados apenas depois de preços e opções apresentados** — no ramo cliente-não-registado, os formulários de dados (BP130 / BP131 no `agendamento.bpmn`) surgem depois dos sub-processos de preparar serviços e gerar opções. Reduz registos órfãos face a criar logo no início do fluxo.
- **Falha explícita quando falta `RegraPreco`** ([agendamentos.js:59](camunda/workers/services/agendamentos.js#L59)) — se a clínica adicionar um tipo de serviço sem cobrir todos os portes, o sistema falha visivelmente. Alternativa: default silencioso → dados incorrectos na BD sem alerta.
- **Capacidade multi-ocupação nas salas** ([reservas.js:131-165](camunda/workers/services/reservas.js#L131)) — funcionário é exclusivo; salas com capacidade > 1 (Polivalente cap 3, Tratamentos cap 2) aceitam múltiplas ocupações simultâneas. O scheduler prefere salas especializadas antes da polivalente — mantém a polivalente livre para casos sem alternativa.

### Cenários edge / munição defensiva

- **Recuperação transparente em conflito de negócio** — quando a opção seleccionada colide com outro processo paralelo, o BPMN devolve o utilizador à user task de selecção com dados de cliente / animal / serviços preservados. Sem trabalho perdido.
- **Faturação idempotente** ([faturacao.js:34-38](camunda/workers/services/faturacao.js#L34)) — se `gerarFatura` for reexecutado (timeout, retry Camunda), devolve a fatura existente em vez de duplicar. Snapshot imutável por princípio.
- **Notificações best-effort** ([notificacoes.js:106-117](camunda/workers/services/notificacoes.js#L106)) — falhas de SMTP são logadas mas não propagadas. O agendamento não deixa de ser válido por causa de um email.
- **Estados libertam recursos automaticamente** ([reservas.js:20](camunda/workers/services/reservas.js#L20)) — agendamentos `CANCELADO`, `NAO_COMPARECEU` ou `CONCLUIDO` deixam de bloquear disponibilidade. Nenhum cleanup explícito — basta a mudança de estado.
- **Housekeeping automático de reservas expiradas** ([_shared.js:29](camunda/workers/workers/reservas/_shared.js#L29)) — após cada agendamento criado, o worker `libertar-reservas-temporarias` limpa expiradas de outros processos. Sem cron dedicado.
- **Métodos de pagamento validados via enum Prisma** ([faturacao.js:117](camunda/workers/services/faturacao.js#L117)) — validação delegada ao schema (`MetodoPagamentoEnum`). Fonte de verdade única na BD.

### Testes (QA)

- **Integração E2E Camunda ↔ BD** — [`camunda/test-single.mjs`](camunda/test-single.mjs) arranca o motor e exercita end-to-end o fluxo de criação seguido de **um dos 4 caminhos** do ciclo de vida (`ATENDER`, `CANCELAR`, `NAO_COMPARECEU`, `REAGENDAR`). Selecção via constante `GESTAO_ACCAO` no topo do ficheiro. Valida estados, faturação e integridade das reservas ponta a ponta.
- **Cypress (frontend, salas)** — [`frontend/cypress/e2e/salas.cy.js`](frontend/cypress/e2e/salas.cy.js) — testes E2E de interface para o módulo de gestão de salas.
- **Jest (backend)** — [`backend/src/__tests__/`](backend/src/__tests__/) — testes de repositório e API para `agendamentos`, `faturas`, `reservas`, `salas` e `solucoes` contra base de dados real.
- **Jest + Testing Library (frontend)** — [`frontend/src/__tests__/`](frontend/src/__tests__/) — componentes isolados com mocks.
- **CI** — GitHub Actions corre lint + testes de backend e frontend em cada push / PR ([.github/workflows/ci.yml](.github/workflows/ci.yml)).




## 🚀 Como correr o projeto

1. Clonar o repositório
    - git clone "repo-url"
2. Instalar dependências (on root)
    - npm run install:all
3. Iniciar o projeto (on root)
    - npm run project


O projeto corre por defeito em:
👉 http://localhost:3000

## Login (modo desenvolvimento)

Depois de correr o seed (`cd backend && npm run db:seed`), ficam disponiveis duas contas standard:

| Tipo | Email | Password |
| --- | --- | --- |
| Administrador | `admin@bet.com` | `Admin123!` |
| Funcionario | `funcionario@bet.com` | `Funcionario123!` |

Apos login o utilizador e redirecionado para `/home` e a sessao fica guardada em `localStorage`.

## Email de convites

Ao gerar um convite em `/contas`, o backend cria um token de definicao de palavra-passe e tenta enviar email ao funcionario.

Configuracao no `backend/.env`:

```env
DISABLE_EMAILS=true
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USER=...
MAIL_PASS=...
MAIL_FROM=noreply@bet.pt
FRONTEND_BASE_URL=http://localhost:3000
```

Em desenvolvimento, se `DISABLE_EMAILS=true`, o email nao e enviado e o link continua a aparecer na pagina para testes. Para enviar pelo Mailtrap/SMTP, muda para `DISABLE_EMAILS=false` e reinicia o backend.

## 🧭 Estrutura geral do projeto

```
baths/
 ├─ backend/                  # Node/Express + Prisma + Postgres
 │   ├─ prisma/               # schema, migrações, seed
 │   └─ src/
 │       ├─ repositories/     # acesso a dados (Prisma)
 │       ├─ __tests__/        # Jest + supertest
 │       └─ server.js         # routing REST + Swagger
 │
 ├─ frontend/                 # React (Create React App)
 │   └─ src/
 │       ├─ pages/            # uma pasta por área (calendar, agendamentos, faturas, clientes, ...)
 │       ├─ components/       # dialogs, forms e widgets partilhados
 │       ├─ utils/            # helpers puros (calendar, filtros, camundaWizard)
 │       └─ routes.jsx        # mapa de rotas + guards (Private/Admin)
 │
 └─ camunda/                  # workflows BPMN + workers external task
     ├─ workflows/            # .bpmn (agendamento, gestao_agendamento, sub_*)
     └─ workers/
         ├─ services/         # lógica de domínio (Prisma)
         └─ workers/          # 1 ficheiro por topic, prefixado pela ordem no BPMN
```

## ⚠️ Regras simples (importantes)

Para manter o projeto estável:

- Cada feature numa branch

- PR obrigatório para merge

- Não mexer em `routes.jsx` (mapa de rotas) sem avisar a equipa

Estas regras evitam conflitos e retrabalho.

## Docker + Camunda (guia rapido)

> **Atalho:** na raiz, `npm start` faz `camunda:boot` (sobe containers + deploya BPMN) e arranca os workers numa unica consola. Os passos manuais abaixo continuam disponiveis para debug.

### Pre-requisitos
- Docker Desktop instalado e a correr
- Node.js 18+ instalado
- Dependencias do projeto instaladas (`npm install`)

### Primeira execucao (na pasta \baths)
1. Subir Postgres + Camunda:
   - `npm run camunda:up`
2. Ver logs (opcional):
   - `npm run camunda:logs`
3. Fazer deploy dos BPMN em `camunda/workflows/`:
   - `npm run camunda:deploy`
4. Abrir Camunda:
   - `http://localhost:8080/camunda`
5. OU simplesmente correr:
   - `npm run camunda:boot`
   
Nota: com `example.enabled: false`, no primeiro acesso vais criar o user admin manualmente na pagina de setup.

### Scripts disponiveis
- `npm start` (na raiz): atalho para `camunda:boot` + workers
- `npm run project` (na raiz): arranca o projecto inteiro (Postgres + migrations + seed + Camunda + deploy BPMN + backend + frontend + workers, em paralelo via `concurrently`)
- `npm run camunda:up`: sobe containers em background
- `npm run camunda:down`: para e remove containers (mantem dados)
- `npm run camunda:logs`: segue logs do servico Camunda
- `npm run camunda:restart`: reinicia stack mantendo volume
- `npm run camunda:deploy`: deploy BPMN para o engine REST
- `npm run camunda:boot`: sobe stack e faz deploy BPMN de seguida
- `npm run camunda:wipe-processes`: apaga deployments/processos sem apagar utilizadores
- `npm run camunda:clean`: remove containers + volumes (apaga tudo, incluindo users)
- `npm run camunda:reset`: clean total e rebuild da stack

### Persistencia de dados
- O volume `pgdata` guarda os dados do Postgres entre reinicios do Docker/PC.
- Se usares `camunda:down`, os users continuam la.
- Se usares `camunda:clean` ou `camunda:reset`, os dados sao apagados.

Swagger UI local: http://localhost:8081

## Startup guide (Backend + DB + Frontend)

> **Atalho recomendado:** `npm run project` na raiz faz tudo numa so consola (BD + Camunda + backend + frontend + workers). Os passos manuais abaixo sao uteis quando queres arrancar apenas uma parte ou debugar.

### Terminal 1 - Backend + Postgres
Na raiz do projeto (`\baths`):

1. Entrar no backend:
   - `cd backend`
2. Bootstrap completo da BD + Prisma (atalho recomendado):
   - `npm run db:full`
3. OU manualmente:
   - `npm run db:up`
   - `npm run db:prepare`
   - `npm run db:wait`
   - `npm run db:baseline`
   - `npm run db:migrate`
   - `npm run prisma:generate`
   - `npm run db:seed`
4. Iniciar o backend:
   - `npm start`

Nota: `npm run prisma:pull` fica apenas para introspecao pontual, nao faz parte do fluxo normal de migracoes.

Backend API:
- `http://localhost:5000` (Swagger em `http://localhost:5000/api-docs`)

### Prisma Studio (interface grafica da BD)
Na pasta `backend`:
- `npm run prisma:studio`

Depois abre o URL mostrado no terminal (normalmente `http://localhost:5555`).

### Terminal 2 - Frontend
Na raiz do projeto (`\baths`):

1. Entrar no frontend:
   - `cd frontend`
2. Instalar dependencias (se ainda nao estiverem instaladas):
   - `npm install`
3. Iniciar a app:
   - `npm start`

Frontend:
- `http://localhost:3000`

### Ordem recomendada
1. `db:full`
2. `backend npm start`
3. `frontend npm start`


## Testes Automatizados

### Backend
Os testes do backend usam **Jest** e estão divididos em dois tipos:
- **Testes de repositório** — testam diretamente as funções dos repositórios contra a base de dados real.
- **Testes de API** — testam os endpoints HTTP contra a base de dados real.

Na pasta `backend`:
`npm test`

**Requisitos antes de correr os testes:**
1. Docker a correr (`npm run db:up`)
2. Base de dados preparada (`npm run db:full`)
3. Ficheiro `.env` configurado (ver `.env.example`)

### Frontend

Os testes do frontend usam **Jest + Testing Library** e testam componentes React de forma isolada com dados mockados.

Na pasta `frontend`:
`npm test`

Não requerem backend nem base de dados a correr.

### Integração end-to-end de workflows Camunda

A pasta `camunda/` inclui o `test-single.mjs` que arranca o motor e exercita end-to-end o fluxo de criação de agendamento (`agendamento.bpmn`) seguido de **um** dos 4 caminhos do `gestao_agendamento.bpmn` — `ATENDER`, `CANCELAR`, `NAO_COMPARECEU` ou `REAGENDAR`. O caminho a testar selecciona-se na constante `GESTAO_ACCAO` no topo do ficheiro `camunda/test-single.mjs`; para cobrir todos basta alterar a constante e voltar a correr.

Na raiz do projeto:
`npm run camunda:test-single`

Requer Camunda + Postgres a correr (`npm run camunda:boot` na raiz).


## Integração Contínua (CI)

O projecto tem um pipeline CI configurado com **GitHub Actions** que corre automaticamente em cada push ou pull request.

O pipeline está dividido em 5 jobs que correm pela seguinte ordem:
`backend-lint -> backend-tests`
`frontend-lint -> frontend-tests -> frontend-build`

`backend-lint`    # Verifica qualidade do código do backend com ESLint
`backend-tests`   # Cria BD limpa, aplica migrações, seed e corre testes
`frontend-lint`   # Verifica qualidade do código do frontend com ESLint
`frontend-tests`  # Corre testes Jest + Testing Library
`frontend-build`  # Faz build de produção do frontend

O resultado aparece no separador **Actions** do repositório GitHub — ✅ se passar, ❌ se falhar.
