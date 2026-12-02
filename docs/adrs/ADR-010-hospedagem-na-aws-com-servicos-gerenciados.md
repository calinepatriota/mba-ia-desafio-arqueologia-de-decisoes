# ADR-010: Produção na AWS, com RDS e ElastiCache

- Status: Accepted
- Data: 2021-06-07
- Supersedes: [ADR-003](ADR-003-hospedagem-em-uma-vps-unica.md)
- Relates to: [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md)

## Contexto e problema

A produção rodava em uma única VPS ([ADR-003](ADR-003-hospedagem-em-uma-vps-unica.md)). O registro da mudança só aparece depois de concluída: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md`, 2021-06-07, uma segunda-feira; a sexta anterior é 2021-06-04).

A primeira menção à AWS nas fontes é de 2020-02-12, quando o SQS foi descartado para a fila: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael Lima, `contexto/slack/arquitetura.md`). No anúncio de 2021-06-07, Juliana Prado responde "finalmente". As duas falas mostram que a ida para a AWS era uma possibilidade antes de 2021, mas nenhuma diz por quê.

Needs Input: o problema que motivou a saída da VPS não está registrado. Há sinais de aperto na VPS em 2020 (disco, Postgres à tarde), mas nenhuma fonte os liga à decisão de migrar.

## Opções consideradas

1. AWS, com banco (RDS) e Redis (ElastiCache) gerenciados.
2. Needs Input: nenhuma alternativa aparece nas fontes. Não há registro de que permanecer na VPS, outro provedor ou outro arranjo tenham sido avaliados.

## Decisão

Mover a produção para a AWS. A data adotada é a do registro de conclusão.

Needs Input: motivo, data em que a decisão foi tomada e quem a tomou.

## Consequências

### Positivas

- Needs Input: as fontes não registram benefícios esperados nem atribuem ganhos à migração. O que elas mostram acontecendo depois, sem afirmar que a migração era para isso: segunda instância atrás de balanceador (2021-08) e adoção do S3 e das sessões no ElastiCache ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](ADR-012-sessoes-no-redis.md)).

### Negativas

- Needs Input: custos ou desvantagens aceitos não estão registrados. Há registro posterior de janela de indisponibilidade para atualizar o RDS (`contexto/slack/arquitetura.md`, 2024-02-07).

## O que o repositório mostra e o que não mostra

A infraestrutura de produção não está no repositório: não há IaC nem pipeline. O repositório mostra a saída da VPS (`cad4e26` remove os scripts de deploy, crontab e supervisor) e o agendador em contêiner próprio no ambiente de desenvolvimento (`d93c79b`). O commit `69b2887` (2021-05-11, configuração para rodar atrás de load balancer) é anterior ao anúncio, mas sua mensagem não cita a AWS; a ligação entre os dois não está provada. A confiança em todos os proxies definida nesse commit não está mais no HEAD: saiu no upgrade `40d1dc9`.

## Evidências

- Commits: `cad4e26` (2021-06-08), `d93c79b` (2021-06-15), `69b2887` (2021-05-11).
- Arquivos: `scripts/deploy.sh` (removido em `cad4e26`), `docker-compose.yml`, `app/Http/Middleware/TrustProxies.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10), `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura).
