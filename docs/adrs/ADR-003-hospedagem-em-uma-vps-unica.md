# ADR-003: Hospedagem de produção em uma única VPS

- Status: Superseded
- Data: 2019-04-02
- Superseded by: [ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md)
- Relates to: [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O MVP precisava de um ambiente de produção até julho de 2019 (`contexto/atas/2019-04-02-kickoff-tecnico.md`).

## Opções consideradas

1. Uma VPS contratada pelo CTO, que cuidaria do servidor e dos backups.
2. Needs Input: as fontes de 2019 não registram outras opções de hospedagem.

## Decisão

Opção 1. A ata registra: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups". O documento de 2019 descreve nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, com backup diário do banco.

Needs Input: o motivo de ter escolhido uma VPS não está registrado.

## Consequências

### Positivas

- Needs Input: as fontes não registram vantagens atribuídas à VPS.

### Negativas

Problemas registrados no período em que a VPS vigorou. As fontes não os apresentam como desvantagens aceitas na escolha.

- O disco chegou a 85% em 2020 e a limpeza de dumps antigos foi manual (`contexto/slack/arquitetura.md`, 2020-05-06 e 2020-05-11).
- O Postgres "já fica apertado na VPS de tarde" e o SMTP do provedor ficava lento à tarde (`contexto/slack/arquitetura.md`, 2020-02-11 e 2020-02-12).

Há uma pequena divergência sobre o backup: a ata diz que Rafael "cuida do servidor e dos backups"; `docs/ARQUITETURA.md` diz "backup diário do banco feito pelo provedor". As duas podem descrever partes do mesmo arranjo; Needs Input para confirmar quem fazia o quê.

## Evidências

- Commits: `48fa4b5` (2019-06-25, script de deploy na VPS), `cad4e26` (2021-06-08, remoção dos scripts da VPS).
- Arquivos: `scripts/deploy.sh` e `scripts/crontab` (existiram até `cad4e26`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md`.
