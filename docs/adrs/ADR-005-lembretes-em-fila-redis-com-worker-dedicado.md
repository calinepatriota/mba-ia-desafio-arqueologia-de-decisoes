# ADR-005: Envio de lembretes por fila Redis com worker dedicado

- Status: Accepted
- Data: 2020-02-12
- Relates to: [ADR-002](ADR-002-postgresql-como-banco-de-dados.md), [ADR-003](ADR-003-hospedagem-em-uma-vps-unica.md), [ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md), [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

O comando `lembretes:enviar` rodava no cron a cada 10 minutos e enviava os e-mails de forma síncrona, uma conexão SMTP por e-mail. Em fevereiro de 2020 uma execução levou 14 minutos; a seguinte começava antes de a anterior terminar e as duas pegavam os mesmos agendamentos. A Clínica Movimento reclamava de lembretes duplicados e triplicados (`contexto/slack/arquitetura.md`, 2020-02-11).

## Opções consideradas

1. Só `withoutOverlapping` no agendador (paliativo).
2. Fila com driver `database`.
3. Fila com SQS.
4. Fila com Redis e um worker em contêiner separado.

## Decisão

Opção 4, com `withoutOverlapping` junto. O comando virou `lembretes:enfileirar`, que só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes`, separada da `default`. Um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes.

Motivos para descartar as demais:

- opção 1 sozinha resolveria a duplicação, mas não o tempo: a execução seguinte seria pulada e os lembretes atrasariam;
- `database`: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, e havia a dúvida de em qual schema a tabela ficaria;
- SQS: o sistema não estava na AWS e não se queria abrir conta só para ter fila ("se um dia a gente for pra lá a gente revê").

## Consequências

### Positivas

- A seleção passou a rodar em 3 segundos e não houve reclamação de duplicado no dia seguinte ao deploy (`contexto/slack/arquitetura.md`, 2020-02-17 e 2020-02-18).
- No incidente de 2022 os jobs de lembrete que falharam ficaram no Redis e puderam ser reenviados, embora cerca de 300 lembretes tenham perdido o horário do atendimento (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- Um serviço (Redis) e um processo (worker) a mais para operar; o contêiner foi proposto no próprio canal ("sobe um container de redis na VPS").
- Timeouts desalinhados viraram ponto de falha: em março de 2024, com o Twilio instável, o job tinha timeout de 120s e o worker o padrão de 60s; o worker matava o job, ele voltava à fila e às vezes o SMS já tinha saído. Resolvido em `83763e2` (o `retry_after` de 90s já estava adequado, segundo a própria conversa).

## O que mudou depois sem substituir a decisão

- Com a migração para a AWS, o Redis passou a ser o ElastiCache ([ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md)).
- Em 2021 o agendador ganhou contêiner próprio (`d93c79b`).
- Needs Input: as fontes não voltam a discutir SQS depois da ida para a AWS. Falta saber se a fila foi reavaliada.

## Evidências

- Commits: `e4cf1d5` (2020-02-12, Redis e worker no compose), `2fb26b9` (2020-02-13, job), `d79772d` (2020-02-17, `lembretes:enfileirar`), `6252025` (2020-02-19, `failed_jobs`), `8142e75` (2020-02-27, lock no cache), `83763e2` (2024-03-12).
- Arquivos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18), `docs/postmortems/2022-04-12-deploy-travado.md`.
