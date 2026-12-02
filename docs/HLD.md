# HLD — Horalis (estado atual)

Retrato do sistema no `HEAD` do repositório (último commit de código: `989d7cc`, 2025-11-18), conferido no código. O que vem apenas dos rastros, principalmente a infraestrutura de produção, está marcado como **(rastro)**. Diagramas: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml), [C3](c4/horalis-c3.puml). Decisões: [índice de ADRs](adrs/README.md).

## 1. Objetivo técnico

SaaS de agendamento para clínicas, multi-clínica, com:

- painel web para a equipe da clínica (agenda, pacientes, anexos, profissionais, lista de espera);
- API REST para o app do paciente (horários livres, marcação, reagendamento, cancelamento);
- lembretes automáticos de consulta por WhatsApp, com SMS de fallback;
- isolamento dos dados entre clínicas e proteção de dados sensíveis.

Escala conhecida: 900 clínicas ativas em 2025-02-03 **(rastro: `contexto/slack/geral.md`)**.

## 2. Arquitetura geral

Monólito Laravel 10 em PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), executado em três processos a partir da mesma imagem (web, worker e agendador), com PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), Redis e armazenamento compatível com S3.

```mermaid
flowchart LR
    equipe[Equipe da clínica<br/>navegador] -->|HTTP| nginx
    app_pac[App do paciente] -->|HTTP/JSON| nginx
    nginx -->|FastCGI :9000| web[app: PHP-FPM / Laravel]
    web --> pg[(PostgreSQL)]
    web --> redis[(Redis)]
    web --> s3[(S3)]
    equipe -.->|URL pré-assinada| s3
    sched[scheduler] -->|enfileira| redis
    sched --> pg
    worker[worker] -->|consome| redis
    worker --> pg
    worker -->|HTTPS| wa[WhatsApp Cloud API]
    worker -->|HTTPS| sms[Twilio]
    web -.->|HTTPS| sentry[Sentry]
    worker -.-> sentry
    sched -.-> sentry
```

### Ambientes

| | Desenvolvimento (verificado: `docker-compose.yml`) | Produção **(rastro; não há IaC nem pipeline no repositório)** |
|---|---|---|
| Hospedagem | Docker Compose | AWS ([ADR-010](adrs/ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md)) |
| Web | nginx 1.27.5 + `app` | duas instâncias atrás de balanceador (2021-08-18, postmortem de 2022) |
| Banco | `postgres:16.15-alpine` | RDS (2021-06-07, postmortem de 2022, atualização agendada em 2024-02-07) |
| Redis | `redis:7.2.16-alpine` | ElastiCache (2021-06-07, postmortem de 2022) |
| Arquivos | `adobe/s3mock:4.7.0` | S3 |

Os registros de produção são de 2021 a 2024. Needs Input: topologia de produção atual.

## 3. Componentes

| Componente | Onde | Responsabilidade |
|---|---|---|
| Painel web | `app/Http/Controllers/*.php`, `resources/views/` | Telas Blade, sem build de front-end |
| API v1 | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Contrato do app ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)) |
| Autenticação | `Auth/LoginController.php`, `Api/V1/AuthController.php`, Sanctum | Sessão no painel; token no app ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-tokens-sanctum.md)) |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Contexto da clínica e escopo global ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Upload e URL temporária ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | `app/Criptografia/HashCpf.php`, casts nos models | CPF e notas ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md)) |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Log de mudança de status; marcação da lista de espera. Síncronos |
| Enfileirador | `app/Console/Commands/EnfileirarLembretes.php` | A cada 10 min, `withoutOverlapping` |
| Job de lembrete | `app/Jobs/EnviarLembreteAgendamento.php` | Fila `notificacoes` ([ADR-005](adrs/ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md)) |
| Canais | `app/Lembretes/` | Interface ([ADR-006](adrs/ADR-006-interface-de-canal-para-lembretes.md)), WhatsApp e fallback ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)), SMS ([ADR-007](adrs/ADR-007-sms-via-twilio-como-canal-de-lembrete.md)) |
| Comandos manuais | `relatorios:faltas`, `pacientes:criptografar` | Relatório de faltas; conversão de dados antigos |

## 4. Fluxo de requisição

### Painel

nginx → PHP-FPM → middlewares `web` (cookies, sessão no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)), CSRF) → `auth` → `tenant` (`IdentificarTenant` carrega a clínica do usuário e a define no `TenantContext`) → controller → models com escopo global → view Blade.

### API: marcação

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo` opcional; devolve o token.
2. Chamadas seguintes: `Authorization: Bearer`, middlewares `throttle:api`, `auth:sanctum`, `tenant` (clínica do dono do token).
3. `POST /api/v1/agendamentos`: transação com `lockForUpdate` no profissional; conflito devolve 409; horário fora da agenda, 422; sucesso, 201. Com `reagendar_de`, o anterior é cancelado na mesma transação.

### Lembrete

```mermaid
sequenceDiagram
    participant S as scheduler
    participant R as Redis
    participant W as worker
    participant DB as PostgreSQL
    participant WA as WhatsApp Cloud API
    participant T as Twilio
    S->>DB: por clínica, agendados/confirmados nas próximas 24h (fuso da clínica) sem lembrete
    S->>R: lock por agendamento (1h) e job na fila notificacoes
    W->>R: consome o job
    W->>DB: recarrega o agendamento
    alt paciente aceita WhatsApp
        W->>WA: template
    end
    opt sem aceite ou falha no WhatsApp
        W->>T: SMS
    end
    W->>DB: grava lembrete_enviado_em
```

Job: `tries=3`, `timeout=30`, `backoff=[30,120,300]`; worker: `--tries=3 --timeout=60`; `retry_after=90`. Se nenhum canal envia, o job lança `FalhaNoEnvioDoLembrete`. Cada canal tem um `driver`; o padrão é `log` (nada é enviado ao provedor).

## 5. Modelo de dados

Um único schema, com `tenant_id` nas tabelas de clínica ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

```mermaid
erDiagram
    tenants ||--o{ users : tem
    tenants ||--o{ pacientes : tem
    tenants ||--o{ profissionais : tem
    tenants ||--o{ servicos : tem
    profissionais ||--o{ disponibilidades : tem
    profissionais |o--o{ bloqueios : tem
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : atende
    servicos ||--o{ agendamentos : de
    agendamentos ||--o{ anexos : tem
    pacientes ||--o{ lista_espera : entra
    pacientes ||--o{ personal_access_tokens : possui
```

- `tenants`: `nome`, `slug`, `timezone`.
- `users`: equipe; `email` único global; `papel` (`admin`, `recepcao`, `profissional`).
- `pacientes`: `cpf` criptografado, `cpf_hash`, `email` único por clínica, `senha` do app, `aceita_whatsapp`.
- `agendamentos`: `inicio` e `fim` em hora local da clínica, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` criptografado, `link_teleconsulta`, `convenio`, `lembrete_enviado_em`.
- `anexos`: `caminho` no bucket (`tenants/<id>/agendamentos/<id>/<uuid>`), nome, tipo, tamanho.
- Também: `bloqueios`, `lista_espera`, `password_resets`, `failed_jobs`. Todas as tabelas de clínica citadas, inclusive `disponibilidades`, `bloqueios`, `anexos` e `lista_espera`, têm `tenant_id` (anulável nas sete tabelas alteradas pela migration `2022_06_09_162000`; obrigatório em `lista_espera` e `users`).

Redis guarda fila, cache (inclui os locks de lembrete) e sessões.

## 6. Interfaces públicas

### API `/api/v1`

| Método e rota | Autenticação | Função |
|---|---|---|
| `POST /auth/token` | nenhuma | emite token |
| `GET /horarios` | token | horários livres (`profissional_id`, `servico_id`, `data` não passada) |
| `GET /agendamentos` | token | agendamentos do paciente, 20 por página |
| `POST /agendamentos` | token | marca ou reagenda |
| `DELETE /agendamentos/{id}` | token | cancela agendamento do próprio paciente (404 caso contrário) |

Limite: 60 requisições por minuto, por usuário autenticado ou IP.

### Painel

`/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes` (listar, buscar por CPF, ver, cadastrar), `/profissionais` e `/lista-espera` (só leitura). `GET /health` sem autenticação.

### Saídas

WhatsApp Cloud API (`graph.facebook.com`, versão padrão `v18.0`), API REST do Twilio, S3 e Sentry.

## 7. Escalabilidade

- A aplicação web não guarda estado local: sessão e cache no Redis, anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)). Isso permite mais de uma instância.
- Envio de lembretes fora do ciclo web, em fila; o worker é um processo separado ([ADR-005](adrs/ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md)).
- Migrations rodam uma vez, independentemente do número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- Download de anexos vai direto do navegador ao S3.
- No compose há um worker e um agendador. Needs Input: dimensionamento e limites em produção.

## 8. Segurança

- **Isolamento:** escopo global `TenantScope` e regras de validação filtradas por `tenant_id`; testes em `tests/Feature/Tenancy/`.
- **Dados sensíveis:** `cpf` e `notas_clinicas` criptografados pela aplicação (`APP_KEY`), busca por HMAC-SHA256 com `CPF_HASH_KEY` ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md)).
- **Autenticação:** sessão e CSRF no painel; token Sanctum por login no app ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-tokens-sanctum.md)).
- **Anexos:** URL válida por 10 minutos; tipos `pdf`, `jpg`, `jpeg`, `png`, `txt`, até 10 MB. Bloqueio de acesso público e criptografia do bucket em produção **(rastro, 2021-08)**.
- **nginx:** nega arquivos ocultos; corpo até 20 MB.

## 9. Observabilidade

- Logs no `stderr` (`LOG_CHANNEL=stderr` no `.env.example`).
- Erros não tratados enviados ao Sentry (`app/Exceptions/Handler.php`) quando há DSN; amostragem de traces `0` no exemplo.
- `GET /health` responde `{"status":"ok"}` fixo.
- Mudanças de status e avisos de lista de espera vão para o log; falhas de canal geram `warning`.
- Jobs que esgotam as tentativas vão para `failed_jobs`.
- Não há métricas nem painéis no repositório. Alerta de volume de erros no Sentry foi uma ação do postmortem de 2022 **(rastro; sem confirmação de conclusão)**.

## 10. Riscos

Observações sobre o `HEAD`; não são decisões e nada foi corrigido.

| Risco | Evidência |
|---|---|
| O escopo global não filtra quando não há `TenantContext` (jobs, comandos, tinker). Cada ponto precisa filtrar à mão | `app/Tenancy/TenantScope.php` |
| A ata de 2022 previa `tenant_id` no payload dos jobs; o job carrega só o id do agendamento e não define o contexto | `app/Jobs/EnviarLembreteAgendamento.php`, `contexto/atas/2022-05-20-reuniao-tenancy.md` |
| Papéis são gravados e exibidos, mas nenhuma rota ou policy os verifica | `app/Providers/AuthServiceProvider.php`, `routes/web.php` |
| Tokens do app não expiram e não há rota para revogar (logout do app) | `config/sanctum.php`, `routes/api.php` |
| O login do painel não tem limite de tentativas (o grupo `web` não usa `throttle`) | `app/Http/Kernel.php`, `routes/web.php` |
| Marcação pelo painel não usa transação nem lock (a API usa) e não confere a faixa de disponibilidade | `app/Http/Controllers/AgendamentoController.php` |
| Feriados móveis cadastrados só até 2020: de 2021 em diante não bloqueiam a agenda | `config/feriados.php` |
| `AvisarListaEspera` só marca `avisado_em` e escreve no log; nenhuma mensagem é enviada ao paciente | `app/Listeners/AvisarListaEspera.php` |
| Não há rota nem comando para criar clínica, usuário, profissional, serviço, disponibilidade, bloqueio ou entrada na lista de espera; só seeders. `tenants:criar` saiu em `827b1b7` | `routes/web.php`, `app/Console/Commands/`, `database/seeders/` |
| `TrustProxies` deixou de confiar nos proxies no upgrade `40d1dc9` (antes `'*'`, definido em `69b2887`); se produção ainda estiver atrás de balanceador **(rastro, 2021-08 e 2022-04)**, IP e esquema podem sair errados | `app/Http/Middleware/TrustProxies.php` |
| `tenant_id` é anulável em sete tabelas de clínica: um registro criado sem contexto pode ficar sem clínica | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Tenancy/BelongsToTenant.php` |
| `/health` não verifica banco, Redis nem S3 | `routes/web.php` |
| Com driver `log`, telefone e mensagem do paciente vão para o log | `app/Lembretes/Canais/LogCanal.php` |
| `.env.example` traz `APP_KEY` e `CPF_HASH_KEY` fixas e `APP_DEBUG=true`; sem procedimento de rotação de chaves nas fontes | `.env.example` |
| O mesmo Redis concentra fila, cache e sessões | `docker-compose.yml`, `config/queue.php`, `config/session.php` |
| Produção não é reproduzível pelo repositório (sem IaC e pipeline) | árvore do repositório |
| `docs/ARQUITETURA.md` descreve 2019 (schemas, disco local, e-mail, VPS) e não deve ser lido como atual | `docs/ARQUITETURA.md` |
