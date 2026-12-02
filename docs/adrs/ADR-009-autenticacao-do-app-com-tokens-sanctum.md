# ADR-009: Autenticação do app do paciente com tokens opacos do Laravel Sanctum

- Status: Accepted
- Data: 2021-02-17
- Depends on: [ADR-008](ADR-008-api-rest-versionada-na-url.md)
- Amended by: [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

A API do app precisava autenticar pacientes e permitir derrubar o acesso, por exemplo quando o paciente perde o celular ou a clínica o bloqueia (`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

1. JWT com `tymon/jwt-auth`, com blacklist no cache ou token curto com refresh.
2. Laravel Sanctum: token opaco guardado no banco.

## Decisão

Opção 2, com um token por dispositivo. O JWT stateless é difícil de revogar, e com blacklist ou refresh "a gente reinventa sessão em cima de jwt". Com Sanctum, revogar é apagar a linha; além disso é oficial do Laravel, uma dependência de terceiro a menos.

Em 2021-02-18 definiu-se ainda que a tabela `personal_access_tokens` ficaria no schema da clínica e que o app enviaria o slug da clínica no login e no header `X-Clinica`.

## O que a [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) alterou

Com o schema único, a tabela de tokens passou para o `public` e a clínica passou a ser determinada pelo dono do token. O middleware por cabeçalho criado em `827b1b7` foi removido em `9356b12`. O login continua recebendo o campo `clinica`. A escolha do Sanctum não mudou.

## Consequências

### Positivas

- Revogação possível apagando o token no banco (conversa de 2021-02-17).

### Negativas

- Enquanto havia um schema por clínica, a aplicação precisava saber a clínica antes de validar o token, o que exigiu o slug no cabeçalho (conversa de 2021-02-18).
- Needs Input: a política de expiração de tokens não aparece nas fontes. No código, `config/sanctum.php` tem `expiration => null`.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala Sanctum), `e75f608` (2021-03-04, login por token), `9356b12` (2022-07-12), `40d1dc9` (2023-07-11, coluna `expires_at` no upgrade).
- Arquivos: `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`, `config/sanctum.php`, `app/Models/Paciente.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (removido em `9356b12`).
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18), `contexto/atas/2022-05-20-reuniao-tenancy.md`.
