# ADR-008: API REST para o app do paciente, versionada na URL, dentro do monólito

- Status: Accepted
- Data: 2021-02-17
- Depends on: [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Foi fechado o escopo do app do paciente (ver horários livres, marcar, ver e cancelar agendamentos). Até então tudo era Blade, e o app precisava de uma API (`contexto/slack/arquitetura.md`, 2021-02-17). Apps de loja não podem ser forçados a atualizar, então versões antigas continuam instaladas por meses.

## Opções consideradas

1. REST com a versão na URL (`/api/v1/...`).
2. Versão em header.

## Decisão

Opção 1, com a API no mesmo monólito, em `routes/api.php`. O contrato não pode ser quebrado: mudança grande vira `/api/v2` e a `v1` continua viva até os usuários atualizarem. O versionamento por header foi reconhecido como possivelmente mais "correto", mas a URL é mais fácil de enxergar no log e de rotear, e no app é só a base URL.

## Divergência com o documento de 2019

`docs/ARQUITETURA.md` previa um app React Native "consumindo uma API GraphQL". A decisão de 2021 foi REST. Adotada a conversa de 2021, porque é posterior, registra a decisão e coincide com o código; o documento de 2019 é uma lista de próximos passos. Needs Input: a conversa de 2021 não menciona GraphQL, então não se sabe por que ele foi deixado de lado.

## Consequências

### Positivas

- Em 2023 o app 3.0 continuava usando `/api/v1`, sem necessidade de `v2` (`contexto/slack/arquitetura.md`, 2023-08-01); o upgrade para Laravel 10 não mudou a API para fora (2023-07-05).
- Recursos novos entraram na própria `v1`, como o reagendamento por um campo opcional `reagendar_de` (`09c6423`).

### Negativas

- O compromisso de não quebrar o contrato restringe mudanças na `v1` enquanto houver app antigo instalado (conversa de 2021-02-17).

## Evidências

- Commits: `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11), `b267361` (2021-03-17), `4f09b9c` (2021-03-23), `09c6423` (2024-01-16).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01), `docs/ARQUITETURA.md`.
