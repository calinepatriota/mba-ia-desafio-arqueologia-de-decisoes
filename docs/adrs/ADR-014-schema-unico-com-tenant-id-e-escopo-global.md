# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- Status: Accepted
- Data: 2022-05-20
- Supersedes: [ADR-004](ADR-004-isolamento-por-um-schema-por-clinica.md)
- Depends on: [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md)
- Amends: [ADR-009](ADR-009-autenticacao-do-app-com-tokens-sanctum.md)

## Contexto e problema

Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com erro 500 nas clínicas ainda não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`). A reunião de 2022-05-20 fixou os dois problemas a resolver: o tempo de migration cresce com o número de clínicas (previsão de mais de 600 até o fim de 2023) e o deploy tem estado misto.

## Opções consideradas

1. Manter um schema por clínica e migrar em paralelo (protótipo: cerca de 50 minutos com 8 processos).
2. Um banco por clínica.
3. Schema único com Row Level Security (RLS) do Postgres.
4. Schema único com coluna `tenant_id` e escopo global na aplicação.

## Decisão

Opção 4: todas as tabelas de clínica com `tenant_id`; trait `BelongsToTenant` com escopo global que filtra e preenche o campo; middleware que identifica a clínica pelo usuário logado ou pelo token; `tenants:migrate` deixa de existir. Condição: só migrar depois da criptografia de campos ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-com-hash-de-busca.md)).

Motivo: a migration roda uma vez só e o deploy deixa de ter estado misto.

Por que as outras foram descartadas:

- paralelismo só reduz o tempo, mantém o crescimento e o estado misto e é limitado pela carga do banco;
- um banco por clínica piora a migração e a gestão de conexões;
- RLS conflita com o pool de conexões (risco de uma requisição herdar a clínica da anterior) e ninguém do time dominava. Registrado que pode ser revisitado.

## Divergência sobre o motivo

| Fonte | Motivo apresentado |
|---|---|
| Ata de 2022-05-20 | O deploy. A economia de RDS foi citada como efeito colateral e "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia". |
| `contexto/slack/geral.md`, 2023-10-17 | A CEO pergunta se "a unificação do banco foi pra economizar no RDS" e Thiago responde "sim, a conta caiu bastante depois disso". |

**Adotada a ata.** É o registro do dia da decisão, redigido por participante, e trata explicitamente do ponto; é coerente com o postmortem e com a ação que originou a reunião. A mensagem de 2023 é uma conversa de memória, 17 meses depois, para um slide de conselho; ela atesta que a conta caiu, não por que se decidiu. A própria nota de exportação avisa que "as pessoas falam de memória".

## Consequências

### Positivas

- Ganho esperado na ata: migration única, sem estado misto. No repositório, voltou a ser `php artisan migrate`.
- Menos conexões e metadados, com possibilidade de instância RDS menor (efeito colateral previsto).
- A migração dos dados foi feita em uma janela de sábado, com contagens conferidas (`contexto/slack/arquitetura.md`, 2022-06-27).

### Negativas

- A separação física deixou de existir: consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigações decididas: testes de isolamento (`f61f605`) e revisão obrigatória desses usos.
- Na reescrita do comando de lembretes nessa mudança (`827b1b7`), a comparação passou a usar o `now()` do Postgres em UTC e os lembretes saíram 3 horas adiantados até a correção em `81c9949` (`contexto/slack/geral.md`, 2022-11-08).

## O que o código mostra em relação ao que foi decidido

- A ata previa que "os jobs carregam o `tenant_id` no payload". O job do HEAD (`app/Jobs/EnviarLembreteAgendamento.php`) carrega só o `agendamentoId` e não define o `TenantContext`. Needs Input: se a mudança foi deliberada.
- Logo após a remoção dos schemas, a API identificava a clínica pelo cabeçalho (`IdentificarTenantPorCabecalho`, criado em `827b1b7`); em `9356b12` passou a usar o dono do token. Isso altera o arranjo de 2021 da [ADR-009](ADR-009-autenticacao-do-app-com-tokens-sanctum.md).
- Needs Input: não há registro de que a confirmação da conversão dos dados antigos (ação com prazo 2022-05-27) tenha sido concluída antes da janela.

## Evidências

- Commits: `396964c` (2022-06-07), `e75b0d0` (2022-06-08), `08fab1a` (2022-06-09), `f60eb60` (2022-06-14), `f61f605` (2022-06-21), `827b1b7` (2022-06-28), `9356b12` (2022-07-12), `d7a7363` (2022-08-09).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php` (removido em `d7a7363`).
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/geral.md`, `contexto/slack/arquitetura.md`.
