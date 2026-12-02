# ADR-007: SMS pelo Twilio como canal de lembrete no lugar do e-mail

- Status: Accepted
- Data: 2020-03-10
- Depends on: [ADR-006](ADR-006-interface-de-canal-para-lembretes.md)
- Amended by: [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Seis clínicas relataram que o paciente não lia e-mail; a Odonto Vila Mariana mediu 22% de faltas em fevereiro de 2020 (`contexto/slack/arquitetura.md`, 2020-03-10).

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário (por exemplo, 24h e 2h antes).
2. SMS por um provedor externo.
3. WhatsApp.

## Decisão

Opção 2, com o Twilio ("API simples e tem número brasileiro"), sem construir nada próprio. O e-mail sozinho foi descartado porque o problema era o paciente não abrir a mensagem, não o horário. O WhatsApp foi adiado: o oficial era "bem burocrático" na época e SMS dava para fazer rápido.

Needs Input: outros provedores de SMS não aparecem nas fontes. Falta saber se algum foi comparado com o Twilio.

## Consequências

### Positivas

- Canal novo em produção em menos de uma semana, primeiro nas três parceiras (`contexto/slack/arquitetura.md`, 2020-03-16).

### Negativas

- Custo por mensagem e leitura muito menor que a do WhatsApp (avaliação de 2023: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp").
- Dependência do provedor: a instabilidade do Twilio em março de 2024, combinada com timeouts desalinhados entre job e worker, gerou jobs presos e alguns lembretes repetidos (corrigido em `83763e2`).
- Telefones sem DDD precisaram de tratamento (`13eb367`).

## O que a [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) alterou

O SMS deixou de ser o canal principal e passou a ser o fallback. O Twilio continua em uso. O canal de e-mail, que ainda existia como alternativa de configuração, deixou de ser selecionável em `16d93d2` e o arquivo foi apagado em `5b4aca3`.

## Evidências

- Commits: `8aad430` (2020-03-12, canal SMS), `ecca671` (2020-03-16, padrão do canal passa a `sms`), `13eb367` (2020-09-09), `16d93d2` (2023-09-12), `5b4aca3` (2023-12-05).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16, 2023-09-12, 2024-03-12).
