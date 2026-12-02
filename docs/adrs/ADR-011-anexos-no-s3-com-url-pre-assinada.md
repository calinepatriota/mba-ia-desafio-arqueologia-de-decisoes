# ADR-011: Anexos no S3, com download por URL pré-assinada

- Status: Accepted
- Data: 2021-08-10
- Depends on: [ADR-010](ADR-010-hospedagem-na-aws-com-servicos-gerenciados.md)
- Relates to: [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Ao colocar uma segunda instância atrás do balanceador, um exame enviado pela recepção passou a dar 404 de forma intermitente: o anexo ficava em `storage/app/anexos`, no disco local, e upload e download caíam em instâncias diferentes. A segunda instância foi retirada até resolver (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

1. Anexos no S3, com download por URL pré-assinada.
2. Needs Input: nenhuma alternativa (por exemplo, sistema de arquivos compartilhado) aparece na conversa.

## Decisão

Opção 1: o download usa `temporaryUrl`, que expira em poucos minutos, e o arquivo nunca fica público. O bucket foi criado com bloqueio de acesso público e criptografia, e uma role dá à aplicação só `put`/`get`. No código, a validade é de 10 minutos e o caminho é prefixado pela clínica (`tenants/<id>/agendamentos/<id>/`).

## Consequências

### Positivas

- Permitiu voltar a ter duas instâncias; cerca de 41 mil arquivos foram copiados e o teste alternando instâncias passou (`contexto/slack/arquitetura.md`, 2021-08-18).
- O arquivo nunca fica público (conversa de 2021-08-10).

### Negativas

- Exigiu migrar os arquivos existentes por um comando próprio e depois apagar o disco local (`220dd2e`, removido em `d7a7363`).
- O ambiente de desenvolvimento passou a precisar de um serviço compatível com S3 (MinIO em `72295a3`; trocado por S3Mock em `23ac85a`). O diff de `23ac85a` mostra o efeito da troca: saem o contêiner auxiliar `s3-bucket` (`minio/mc`), que criava o bucket depois da subida, e o volume `s3-data`; o S3Mock cria o bucket sozinho pela variável `COM_ADOBE_TESTING_S3MOCK_STORE_INITIAL_BUCKETS`. A mensagem do commit é "bucket criado na subida do s3 local". Needs Input: por que o S3Mock foi escolhido em vez de manter o MinIO não está registrado.
- Observado no código: a URL assinada precisa apontar para um endereço que o navegador alcance, o que levou à configuração de endpoint público separado (`AWS_PUBLIC_ENDPOINT`).

## Evidências

- Commits: `72295a3` (2021-08-10), `1eec607` (2021-08-11), `220dd2e` (2021-08-12), `6ac7756` (2021-08-24), `d83fcc2` (2022-09-15), `d7a7363` (2022-08-09), `23ac85a` (2025-07-08).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (desenho anterior em disco local).
