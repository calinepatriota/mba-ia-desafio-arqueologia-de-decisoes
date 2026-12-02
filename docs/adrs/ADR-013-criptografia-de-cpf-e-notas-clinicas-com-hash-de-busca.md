# ADR-013: Criptografia por campo de CPF e notas clínicas, com hash do CPF para busca

- Status: Accepted
- Data: 2022-05-04
- Relates to: [ADR-004](ADR-004-isolamento-por-um-schema-por-clinica.md)

## Contexto e problema

A equipe avaliava juntar os dados de todas as clínicas, o que retiraria a proteção que vinha da separação por schema ([ADR-004](ADR-004-isolamento-por-um-schema-por-clinica.md)). A DPO orientou, em 2022-05-03, que CPF e notas clínicas fossem gravados já criptografados pela aplicação antes de qualquer unificação (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Opções consideradas

1. Apenas a criptografia em repouso do banco gerenciado, que já estava ativa.
2. Criptografia por campo na aplicação, com hash com chave do CPF para a busca.
3. Criptografar depois, ou ao mesmo tempo que a unificação.

## Decisão

Opção 2, feita antes de mexer na estrutura do banco. O CTO aceitou em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu".

Sobre as datas: a ata de 2022-05-20 diz que os casts e o `cpf_hash` "já estão em produção desde 17/05". Os commits são anteriores: casts em `1be1d22` (2022-05-10) e hash em `98ff77d` (2022-05-12); o de 2022-05-17 é o comando de conversão (`1896d92`). As duas fontes são compatíveis se tudo foi publicado junto em 17/05, mas o repositório não registra a data de deploy.

Implementação: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel; coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`).

A criptografia de disco foi considerada insuficiente porque protege contra roubo de disco ou backup, não contra acesso pela aplicação ou consulta mal escrita. A opção 3 foi desaconselhada pela DPO.

## Consequências

### Positivas

- Quem olha a tabela diretamente não lê CPF nem notas (e-mail da DPO).
- A recepção continua buscando paciente por CPF, pelo hash.

### Negativas

- O CPF não pode mais ser pesquisado diretamente; a busca depende do hash exato (e-mail da DPO).
- A coluna `cpf` precisou virar `text` e os dados existentes precisaram de um comando de conversão (`1896d92`).
- Há duas chaves a manter fora do banco: a de criptografia e a do hash (e-mail da DPO).
- Needs Input: não há procedimento de rotação de chaves nas fontes.

## Evidências

- Commits: `1be1d22` (2022-05-10), `98ff77d` (2022-05-12), `1896d92` (2022-05-17), `0b019de` (2022-05-24).
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (condição para a migração).
