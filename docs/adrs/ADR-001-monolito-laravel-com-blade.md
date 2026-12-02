# ADR-001: Monólito PHP/Laravel com telas renderizadas em Blade

- Status: Accepted
- Data: 2019-04-02

## Contexto e problema

O MVP precisava estar em produção em três clínicas parceiras no começo de julho de 2019, com prazo de três meses declarado inegociável. O time técnico eram duas pessoas (Rafael Lima e Juliana Prado). O escopo era agenda, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório mensal (`contexto/atas/2019-04-02-kickoff-tecnico.md`).

## Opções consideradas

1. Monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React.

## Decisão

Opção 1. Motivos registrados na ata:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não havia espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP eram formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado. Rafael registrou que poderia fazer sentido rever no futuro, se houvesse app ou front mais rico.

## Consequências

### Positivas

- Um único projeto, na stack que o time já dominava; o MVP foi ao ar para as três parceiras em 2019-07-01 (`contexto/slack/arquitetura.md`).
- Quando veio o app do paciente, a API passou a morar no mesmo monólito (ver [ADR-008](ADR-008-api-rest-versionada-na-url.md)).

### Negativas

- Needs Input: as fontes não registram desvantagens aceitas ao escolher o monólito. Falta saber que limitações o time atribui a essa escolha hoje.

## O que mudou depois sem substituir a decisão

- O framework passou por upgrades (Laravel 5.8 → 6 → 8 → 9 → 10), sem mudar a forma de construir o sistema (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).
- `docs/ARQUITETURA.md` (2019) listava como próximos passos um app em React Native "consumindo uma API GraphQL" e "separar a agenda num microsserviço em 2020". No HEAD a agenda continua no monólito (`app/Agenda/Disponibilidade.php`). Needs Input: não há registro de discussão sobre o microsserviço nem de quando ou por que o plano foi abandonado.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial em Laravel 5.8), `92b00f0` (2019-04-01, "remove frontend do skeleton, vamos de blade puro"). Os dois são um dia anteriores à ata: o repositório já estava sendo montado na direção que a reunião registrou como decidida.
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`, `webpack.mix.js` (removido em `92b00f0`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md`.
