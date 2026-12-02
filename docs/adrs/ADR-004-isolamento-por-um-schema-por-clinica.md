# ADR-004: Isolamento entre clínicas com um schema do PostgreSQL por clínica

- Status: Superseded
- Data: 2019-04-02
- Superseded by: [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
- Depends on: [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
- Relates to: [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md)

## Contexto e problema

O sistema guardaria dados de saúde, que a LGPD trata como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

## Opções consideradas

1. Um schema por clínica (`clinica_<slug>`), com as mesmas tabelas em cada um.
2. Banco único com coluna `clinica_id` em cada tabela, filtrada nas consultas.

## Decisão

Opção 1. A aplicação identifica a clínica pelo usuário logado e aponta o `search_path` para o schema certo em cada requisição. A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica". `docs/ARQUITETURA.md` repete o mesmo motivo (LGPD, orientação do advogado).

## Consequências

### Positivas

- Uma consulta esquecida não enxerga outra clínica (ata de 2019).

### Negativas

- Exigiu ferramental próprio para migrar todos os schemas e criar schema de clínica nova (previsto na ata; `tenants:migrate` e `tenants:criar`).
- O tempo de migration passou a crescer com o número de clínicas e o deploy passou a ter estado misto. Em 2022-04-12, com 380 schemas, a migration levou cerca de 5h30 e as clínicas ainda não migradas receberam erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Migration de tabela de clínica colocada na pasta errada criava a tabela só no `public` e quebrava a tela (`docs/ARQUITETURA.md`).

## Evidências

- Commits: `3b304c1` (2019-05-06), `7a4da6a` (2019-05-08, schema por clínica e `search_path`), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `827eee1` (2020-12-02, migração segue se um schema falhar), `827b1b7` (2022-06-28, remoção).
- Arquivos: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php` (removidos em `827b1b7`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`.
