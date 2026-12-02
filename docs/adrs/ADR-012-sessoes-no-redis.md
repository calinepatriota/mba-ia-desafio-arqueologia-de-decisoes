# ADR-012: Sessões do painel no Redis

- Status: Accepted
- Data: 2021-08-10
- Depends on: [ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md)
- Relates to: [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md), [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

Com a segunda instância atrás do balanceador, usuários passaram a ser deslogados sem motivo aparente: a sessão ficava em arquivo (`storage/framework/sessions`) e se perdia quando a requisição trocava de instância (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

1. Sessão no Redis que já existia no ElastiCache.
2. Needs Input: nenhuma alternativa (sticky session, sessão em banco ou em cookie) aparece nas fontes.

## Decisão

Opção 1: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".

O commit que implementa (`4e96d46`) também mudou o driver padrão de cache de `file` para `redis`. Needs Input: a conversa não fala do cache.

## Consequências

### Positivas

- Duas instâncias puderam voltar ao balanceador (`contexto/slack/arquitetura.md`, 2021-08-18).
- Não exigiu serviço novo: reaproveitou a conexão existente.

### Negativas

- Needs Input: nenhuma desvantagem é registrada. Falta saber se o compartilhamento do mesmo Redis entre fila, cache e sessões foi avaliado.

## Evidências

- Commits: `4e96d46` (2021-08-17).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18), `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
