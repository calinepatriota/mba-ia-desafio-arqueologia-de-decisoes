# ADR-002: PostgreSQL como banco de dados relacional

- Status: Accepted
- Data: 2019-04-02
- Relates to: [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O MVP precisava de um banco de dados para agenda e cadastro de pacientes. O kickoff registra a escolha em uma linha, em "Outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)" (`contexto/atas/2019-04-02-kickoff-tecnico.md`).

## Opções consideradas

1. PostgreSQL.
2. Needs Input: nenhuma outra opção aparece nas fontes. Falta saber se outro banco chegou a ser considerado.

## Decisão

Usar PostgreSQL. O repositório já apontava para ele no projeto inicial, um dia antes da reunião.

Needs Input: o motivo da escolha não está registrado. "O Rafael já deixou configurado" descreve o estado do repositório, não explica por que PostgreSQL.

## Consequências

### Positivas

- Observado no repositório (as fontes não o apresentam como vantagem esperada): o mesmo banco sustentou os dois modelos de isolamento entre clínicas: schemas com `search_path` ([ADR-004](ADR-004-isolamento-por-um-schema-por-clinica.md)) e depois schema único ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas

- Needs Input: as fontes não atribuem nenhuma desvantagem à escolha do PostgreSQL. Há um registro de 2020 de que o banco "já fica apertado na VPS de tarde", o que pesou contra usá-lo como fila ([ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md); `contexto/slack/arquitetura.md`, 2020-02-12), mas a fala trata da carga naquela VPS, não da tecnologia.

## Evidências

- Commits: `c5c258b` (2019-04-01, `docker-compose.yml` com `postgres:11` e conexão `pgsql`), `c83bd4a` (2024-05-14, atualização para Postgres 16).
- Arquivos: `docker-compose.yml`, `config/database.php`, `.env.example`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`.
