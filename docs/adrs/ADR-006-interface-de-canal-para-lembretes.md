# ADR-006: Canais de lembrete atrás da interface `CanalLembrete`

- Status: Accepted
- Data: 2020-03-10
- Depends on: [ADR-005](ADR-005-lembretes-em-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O lembrete saía só por e-mail, e a empresa decidiu adotar um segundo canal (SMS, [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)). A CEO avisou que um dia haveria WhatsApp e pediu para deixar preparado (`contexto/slack/arquitetura.md`, 2020-03-10).

## Opções consideradas

1. O job chamar o provedor de SMS diretamente.
2. Uma interface `CanalLembrete`, com cada meio de envio como uma implementação.

## Decisão

Opção 2: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela". A escolha do canal ficou, naquele momento, global e configurada no `.env`, e não por clínica ("por enquanto simples").

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação, com uma cadeia de fallback, quase sem mexer no job; "a interface de 2020 se pagou" (`contexto/slack/arquitetura.md`, 2023-09-12).
- Um canal de log pôde envolver os canais reais em desenvolvimento (`8e6ba6a`, `app/Lembretes/Canais/LogCanal.php`).

### Negativas

- Needs Input: as fontes não registram custo ou limitação atribuída à interface. Falta saber se a escolha de canal por clínica, adiada em 2020, voltou a ser pedida.

## O que mudou depois sem substituir a decisão

A interface ganhou `aceita()` junto com o fallback (`16d93d2`), e a configuração passou de um canal em `.env` (`LEMBRETES_CANAL`) para uma lista fixa em `config/lembretes.php` ([ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

## Evidências

- Commits: `850b301` (2020-03-10, interface), `8e6ba6a` (2020-07-08, canal log), `16d93d2` (2023-09-12, `aceita()` e fábrica de canais).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 e 2023-09-12).
