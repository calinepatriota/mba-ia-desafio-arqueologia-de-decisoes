# ADR-015: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- Depends on: [ADR-006](ADR-006-interface-de-canal-para-lembretes.md)
- Amends: [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)

## Contexto e problema

O WhatsApp era pedido desde 2020. Um piloto em 40 clínicas, em julho e agosto de 2023, reduziu as faltas de 18% (SMS) para 11% (`contexto/slack/geral.md`, 2023-09-12).

## Opções consideradas

1. Continuar só no SMS.
2. WhatsApp por meio de um BSP (provedor intermediário); dois foram olhados.
3. WhatsApp direto pela Cloud API da Meta, com SMS de fallback.

## Decisão

Opção 3. O WhatsApp vira o canal principal em todas as clínicas e vai só para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS.

- Só SMS foi descartado: é caro por mensagem e lido muito menos que WhatsApp.
- BSP foi descartado: cobra por mensagem em cima do que a Meta já cobra e seria mais um intermediário guardando dado de paciente.
- A Cloud API direta ficou simples: um template aprovado e uma chamada HTTP por lembrete.

## Consequências

### Positivas

- Queda de faltas de 18% para 11% nas clínicas do piloto.
- Entrou como mais uma implementação de `CanalLembrete`, com uma cadeia de fallback, quase sem mudar o job.

### Negativas

- Depende de aceite registrado por paciente; em 2023-09-12 o aceite existia só no painel, previsto para "a próxima versão" do app. Needs Input: o repositório não mostra campo de aceite na API.
- Depende de template aprovado no gerenciador da Meta.
- Needs Input: custos e limites da Cloud API aceitos pelo time não estão registrados.

## Evidências

- Commits: `174d1ba` (2023-09-05), `e1dc55f` (2023-09-06), `16d93d2` (2023-09-12), `0e38e8f` (2023-09-19), `5b4aca3` (2023-12-05).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` e `contexto/slack/arquitetura.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
