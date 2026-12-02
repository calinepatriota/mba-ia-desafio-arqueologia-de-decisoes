# Horalis: arqueologia de decisões

Reconstrução das decisões arquiteturais da Horalis (2019 a 2025) e retrato da arquitetura atual, a partir do código, do histórico do git e de rastros incompletos. Enunciado original: [README no commit `683762f`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md).

## Como navegar

| Ordem | Onde | O que é |
|---|---|---|
| 1 | [docs/HLD.md](docs/HLD.md) | Como o sistema é hoje, com riscos |
| 2 | [docs/c4/](docs/c4/) | C4 níveis 1 ([contexto](docs/c4/horalis-c1.puml)), 2 ([containers](docs/c4/horalis-c2.puml)) e 3 ([componentes](docs/c4/horalis-c3.puml)) |
| 3 | [docs/adrs/README.md](docs/adrs/README.md) | Linha do tempo, grafo de relações e candidatos descartados |
| 4 | [docs/adrs/](docs/adrs/) | 15 ADRs em formato MADR |

Quem vai mudar o código deve ler antes a seção de riscos do HLD. `docs/ARQUITETURA.md` é de 2019 e está desatualizado; ele foi usado como rastro e não foi alterado.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| Claude Code (modelo Claude Sonnet 5.5) | Leu rastros, histórico e código, redigiu ADRs, índice, HLD, C4 e este README, e conferiu os rascunhos. Uma única sessão, sem subagentes |

Ferramentas que não são de IA, usadas para conferência: `git`, um script Python temporário de auditoria (hashes, caminhos, datas e citações), PlantUML (`-checkonly`) e `mermaid-cli`.

Os plugins do professor não foram usados. A aplicação não foi executada: o que o HLD afirma sobre o `HEAD` vem de leitura do código.

## Como o trabalho foi organizado

1. **Rastros**, começando por `contexto/LEIA-ME.md`: atas, e-mail, Slack, `docs/ARQUITETURA.md` e o postmortem.
2. **Histórico**: os 163 commits em ordem cronológica, com arquivos alterados e os diffs dos pontos de virada.
3. **Código no `HEAD`**: compose, Dockerfile, rotas, tenancy, lembretes, models, migrations, configuração e testes.
4. **Conferências cruzadas** do que os rastros diziam contra o código (por exemplo, o MinIO citado no Slack já não existe no compose).
5. **ADRs**, depois auditoria por script e releitura contra as fontes.
6. **Índice**, com o grafo gerado a partir dos metadados das próprias ADRs.
7. **HLD e C4**, compilando os diagramas assim que escritos.
8. **README**.

## Prompts

A condução foi curta. O prompt de abertura foi o enunciado do desafio, colado na íntegra, seguido de:

```text
fork ja feito https://github.com/calinepatriota/mba-ia-desafio-arqueologia-de-decisoes
```

O enunciado funcionou como especificação: formato, critérios de aceite e restrições. Trechos dele que mais orientaram a IA:

```text
O desafio cabe em uma frase: reconstruir, a partir do código, do histórico do git e de rastros
incompletos, as decisões arquiteturais da Horalis e o retrato da arquitetura de hoje, sem
inventar nada.
```

```text
Por último, a IA vai ser rápida e convincente. Toda vez que ela afirmar o porquê de uma decisão,
pergunte de onde saiu. Se a resposta for um palpite, você acabou de achar um Needs Input.
```

Depois de uma interrupção durante a leitura das fontes, a retomada foi:

```text
CONTINUE
```

Para a segunda rodada de conferência, a própria IA propôs o prompt abaixo ao autor:

```text
Revise cada ADR como avaliador cético: para cada frase que afirma um motivo, alternativa ou
consequência, aponte o trecho da fonte que a sustenta. O que não tiver trecho vira Needs Input.
```

O autor autorizou os ajustes e a publicação com a mensagem a seguir, e a revisão foi feita com esse critério:

```text
ajuste o que for necessario em em seguida psuh na main
```

## Erros da IA que foram pegos

Todos apareceram nas ADRs. Os três primeiros foram corrigidos antes do primeiro commit; os dois últimos, na revisão cética, antes da publicação.

| Erro no rascunho | Evidência que denunciou | Correção |
|---|---|---|
| A ADR-009 trazia entre aspas "reinventar sessão em cima de jwt", como se fosse literal | O script que procura cada trecho entre aspas nos rastros não o encontrou. O texto em `contexto/slack/arquitetura.md` (2021-02-17 10:27) é "aí a gente reinventa sessão em cima de jwt" | Citação trocada pela literal |
| A ADR-005 listava o `retry_after` entre os parâmetros desalinhados no problema de março de 2024 | Releitura da conversa: o problema era timeout do job (120s) contra o do worker (60s); sobre o `retry_after`, a resposta em 2024-03-12 09:58 foi "sim, já tá em 90" | Consequência reescrita, registrando que o `retry_after` já estava adequado |
| A ADR-010 apresentava segunda instância, S3 e ElastiCache como o que a migração para a AWS "passou a tornar possível" | Nenhuma fonte liga esses fatos ao motivo ou ao ganho da migração; o anúncio de 2021-06-07 só diz que ela terminou | Texto passou a descrever apenas a sequência dos fatos, sob **Needs Input** |
| A ADR-010 listava "Permanecer na VPS" como opção considerada | Nenhuma fonte registra essa avaliação; a única mensagem sobre a migração, de 2021-06-07, anuncia que ela terminou | Opção removida e substituída por **Needs Input** |
| A ADR-002 apresentava como desvantagem do PostgreSQL o banco "apertado" em 2020 | A fala de 2020-02-12 em `contexto/slack/arquitetura.md` trata da carga naquela VPS e da escolha da fila, não do banco escolhido | A consequência negativa passou a **Needs Input**, com a fala citada como contexto |

## Limites conhecidos

- A infraestrutura de produção não está no repositório. O que se diz sobre AWS vem dos rastros e está marcado no HLD.
- Os pontos sem resposta nas fontes estão como **Needs Input** nas ADRs; a lista está no fim do [índice](docs/adrs/README.md).
