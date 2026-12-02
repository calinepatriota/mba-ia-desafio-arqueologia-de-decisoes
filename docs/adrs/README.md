# Decisões arquiteturais da Horalis

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (2019 a 2025). Cada ADR cita suas evidências; o que as fontes não respondem está marcado como **Needs Input**. O retrato do sistema atual está no [HLD](../HLD.md) e nos diagramas [C4](../c4/).

## Linha do tempo

| ADR | Título | Status | Data |
|---|---|---|---|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito PHP/Laravel com telas renderizadas em Blade | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados relacional | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-hospedagem-em-uma-vps-unica.md) | Hospedagem de produção em uma única VPS | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-isolamento-por-um-schema-por-clinica.md) | Isolamento entre clínicas com um schema do PostgreSQL por clínica | Superseded | 2019-04-02 |
| [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md) | Envio de lembretes por fila Redis com worker dedicado | Accepted | 2020-02-12 |
| [ADR-006](ADR-006-interface-de-canal-para-lembretes.md) | Canais de lembrete atrás da interface `CanalLembrete` | Accepted | 2020-03-10 |
| [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md) | SMS pelo Twilio como canal de lembrete no lugar do e-mail | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-api-rest-versionada-na-url.md) | API REST para o app do paciente, versionada na URL, dentro do monólito | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-autenticacao-do-app-com-tokens-sanctum.md) | Autenticação do app do paciente com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md) | Produção na AWS, com RDS e ElastiCache | Accepted | 2021-06-07 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3, com download por URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md) | Criptografia por campo de CPF e notas clínicas, com hash do CPF para busca | Accepted | 2022-05-04 |
| [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Accepted | 2023-09-12 |

```mermaid
timeline
    title Decisões da Horalis
    2019-04-02 : ADR-001 Monólito Laravel + Blade : ADR-002 PostgreSQL : ADR-003 VPS única : ADR-004 Schema por clínica
    2020-02-12 : ADR-005 Fila Redis + worker
    2020-03-10 : ADR-006 Interface CanalLembrete : ADR-007 SMS via Twilio
    2021-02-17 : ADR-008 API REST /api/v1 : ADR-009 Tokens Sanctum
    2021-06-07 : ADR-010 AWS com RDS e ElastiCache
    2021-08-10 : ADR-011 Anexos no S3 : ADR-012 Sessões no Redis
    2022-05-04 : ADR-013 Criptografia de CPF e notas
    2022-05-20 : ADR-014 Schema único + tenant_id
    2023-09-12 : ADR-015 WhatsApp com fallback SMS
```

## Relações entre as ADRs

Setas cheias vão da ADR que declara a ação para a ADR afetada (`supersedes`, `amends`, `depends on`; a relação inversa está nos metadados da outra ponta). Setas tracejadas são `relates to`.

```mermaid
flowchart LR
    A001["ADR-001<br/>Monólito Laravel + Blade"]
    A002["ADR-002<br/>PostgreSQL"]
    A003["ADR-003<br/>VPS única"]:::superseded
    A004["ADR-004<br/>Schema por clínica"]:::superseded
    A005["ADR-005<br/>Fila Redis + worker"]
    A006["ADR-006<br/>Interface CanalLembrete"]
    A007["ADR-007<br/>SMS via Twilio"]
    A008["ADR-008<br/>API REST /api/v1"]
    A009["ADR-009<br/>Tokens Sanctum"]
    A010["ADR-010<br/>AWS com RDS e ElastiCache"]
    A011["ADR-011<br/>Anexos no S3"]
    A012["ADR-012<br/>Sessões no Redis"]
    A013["ADR-013<br/>Criptografia de CPF e notas"]
    A014["ADR-014<br/>Schema único + tenant_id"]
    A015["ADR-015<br/>WhatsApp com fallback SMS"]
    A002 -.->|relates to| A005
    A003 -.->|relates to| A005
    A004 -->|depends on| A002
    A004 -.->|relates to| A013
    A005 -.->|relates to| A010
    A005 -.->|relates to| A012
    A006 -->|depends on| A005
    A007 -->|depends on| A006
    A008 -->|depends on| A001
    A009 -->|depends on| A008
    A010 -->|supersedes| A003
    A011 -->|depends on| A010
    A011 -.->|relates to| A012
    A012 -->|depends on| A010
    A014 -->|supersedes| A004
    A014 -->|amends| A009
    A014 -->|depends on| A013
    A015 -->|depends on| A006
    A015 -->|amends| A007
    classDef superseded stroke-dasharray: 5 5,opacity:0.6
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão só vira ADR se for **estrutural** (afeta a forma do sistema e é cara de reverter), **evidente** (há registro verificável de que foi decidida) e **estável** (vigorou como direção do sistema, não foi passageira).

| Candidato | Evidência | Por que ficou de fora (3 Es) |
|---|---|---|
| Busca de pacientes com Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Estável: não.** Foi anunciado como teste de duas semanas e revertido por não compensar. É evidente, mas nunca virou a direção do sistema. |
| Upgrades de Laravel e PHP (6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Estrutural: não.** Manutenção da mesma escolha ([ADR-001](ADR-001-monolito-laravel-com-blade.md)); "a api não mudou nada pra fora". |
| Versões de Postgres e Redis e tags fixas das imagens | `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc`; `contexto/slack/arquitetura.md` (2024-02-07) | **Estrutural: não.** Atualização de versão sem mudar tecnologia nem desenho. |
| Pint no lugar do php-cs-fixer | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Estrutural: não.** Ferramenta de formatação; não afeta o sistema em execução. |
| Hotfix dos lembretes 3 horas adiantados | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Estrutural: não.** Correção de bug de fuso introduzido em `827b1b7`. O efeito está registrado nas consequências da [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md). |
| Timeout, tentativas e backoff do job | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Estrutural: não.** Ajuste de parâmetros dentro da [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md). |
| Lock e resposta 409 em marcação concorrente | `7be0a67` | **Estrutural: não.** Correção localizada em um endpoint. |
| Remoção do canal de e-mail | `5b4aca3` | **Estrutural: não.** Limpeza de código que já não era selecionável desde `16d93d2`. A troca de canal está nas [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md) e [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md). |
| Evento `AgendamentoStatusAlterado` e listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Estrutural: não**, no tamanho atual: uso local do mecanismo de eventos do Laravel, síncrono, com dois ouvintes. **Evidente: parcial**, não há rastro que discuta a escolha. |
| Extração do serviço de disponibilidade | `e3b2252`, `a09664a`, `8cd4f7d` | **Estrutural: não.** Refatoração interna que reúne regra antes repetida entre painel e API. |
| Sentry para erros | `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md` | **Estrutural: não.** Integração periférica, substituível sem mudar o desenho. Aparece no HLD. **Evidente: parcial**, o motivo da adoção não está registrado. |
| S3 local: MinIO trocado por S3Mock | `72295a3`, `23ac85a` | **Estrutural: não.** Só o ambiente de desenvolvimento; a decisão de usar S3 está na [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md). |
| Agendador em contêiner próprio e entrypoint com migrate/seed | `d93c79b`, `eff7ee9`; `contexto/slack/arquitetura.md` (2025-03-11) | **Estrutural: não.** Organização do compose de desenvolvimento. |
| Regras de deploy (sexta, horário comercial, congelamento) | `contexto/slack/arquitetura.md` (2020-02-14), `contexto/slack/geral.md` (2024-12-13), `docs/postmortems/2022-04-12-deploy-travado.md` | **Estrutural: não.** Processo de equipe, não arquitetura. |
| Lista de espera, teleconsulta, convênio, relatório de faltas | `7af58ab`, `e28ebbc`, `bc6e413`, `da7e7f6` | **Estrutural: não.** Funcionalidades de produto sobre a arquitetura existente. |
| App em GraphQL e agenda como microsserviço | `docs/ARQUITETURA.md` (próximos passos) | **Evidente: não.** São intenções de 2019 sem registro de decisão nem implementação. Citados nas [ADR-001](ADR-001-monolito-laravel-com-blade.md) e [ADR-008](ADR-008-api-rest-versionada-na-url.md). |

## Pendências para o time (Needs Input)

Cada item está detalhado na ADR indicada. O número é a quantidade de marcações.

- [ADR-001](ADR-001-monolito-laravel-com-blade.md): 2
- [ADR-002](ADR-002-postgresql-como-banco-de-dados.md): 3
- [ADR-003](ADR-003-hospedagem-em-uma-vps-unica.md): 4
- [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md): 1
- [ADR-006](ADR-006-interface-de-canal-para-lembretes.md): 1
- [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md): 1
- [ADR-008](ADR-008-api-rest-versionada-na-url.md): 1
- [ADR-009](ADR-009-autenticacao-do-app-com-tokens-sanctum.md): 1
- [ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md): 5
- [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md): 2
- [ADR-012](ADR-012-sessoes-no-redis.md): 3
- [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md): 1
- [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md): 2
- [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md): 2
