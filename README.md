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
9. **Rodadas de conferência e de busca de evidência** (seção seguinte), com correções antes de cada publicação.

## Prompts

O enunciado funcionou como especificação: formato, critérios de aceite e restrições. A condução foi feita em rodadas, cada uma começando com um prompt do autor. Os prompts estão com a redação revisada e estruturada (papel, contexto, tarefa, regras e formato de saída); cada um descreve o que a rodada fez. Os prompts estão com a redação revisada; o conteúdo de cada pedido foi mantido.

### Prompts do autor

**1. Abertura.** O enunciado foi colado na íntegra e adaptado como especificação:

```text
<enunciado do desafio colado na íntegra>

Papel: você é arquiteto de software reconstruindo as decisões de um sistema legado.

Contexto: o enunciado acima é a especificação e traz os critérios de aceite. O fork está em
https://github.com/calinepatriota/mba-ia-desafio-arqueologia-de-decisoes. As fontes são o
código no HEAD, o histórico completo do git e os rastros (contexto/, docs/ARQUITETURA.md e
docs/postmortems/). Comece por contexto/LEIA-ME.md.

Tarefa:
1. Leia os rastros, depois o histórico em ordem cronológica, depois o código.
2. Separe as decisões arquiteturais pela regra dos 3 Es (estrutural, evidente, estável).
3. Produza as ADRs em MADR, o índice, o HLD do HEAD e o C4 dos níveis 1 a 3.

Regras:
- Todo motivo, alternativa ou consequência cita a fonte. Sem fonte, marque Needs Input
  e diga o que falta saber.
- Cite só hashes e caminhos que existem no histórico.
- Não altere nada fora de docs/adrs/, docs/HLD.md, docs/c4/ e README.md.
```

Resultado: leitura dos rastros, do histórico e do código, rascunho das 15 ADRs, auditoria por script, índice, HLD, C4 e README.

**2. Conferência contra os critérios de aceite:**

```text
Atue como o avaliador do desafio. Confira a entrega contra cada critério de aceite,
rodando os comandos do fluxo do avaliador (git cat-file -e, git log -- <caminho>,
git merge-base --is-ancestor, git diff --stat e plantuml -checkonly) em vez de
responder de memória.

Saída: uma tabela com critério, situação (atendido, fraco ou não atendido) e evidência,
seguida do que ainda falta, em ordem de risco de reprovação.
```

Resultado: nova checagem de metadados, seções, hashes, caminhos, compilação do PlantUML e restrições. Apontou o que ainda faltava antes da publicação.

**3. Busca de evidência para cada lacuna:**

```text
Para cada marcação Needs Input nas ADRs, procure no git log -p e nos rastros alguma
evidência que tenha passado despercebida.

Classifique cada marcação como:
- resolvida: mostre o trecho e a fonte;
- estreitada: diga o que se descobriu e o que continua sem resposta;
- confirmada: a lacuna continua.

Regra: não preencha lacuna com inferência. Só conta trecho que afirme o fato.
```

Resultado: das 29 marcações, nenhuma pôde ser resolvida, mas a busca trouxe três fatos:

- o diff de `23ac85a` mostra o que a troca do MinIO pelo S3Mock eliminou (o contêiner que criava o bucket e o volume), o que estreitou a lacuna da ADR-011;
- a primeira menção a uma ida para a AWS é de 2020-02-12, mais de um ano antes da migração, e entrou no contexto da ADR-010;
- a ata de 2022-05-20 diz que a criptografia está em produção "desde 17/05", data posterior aos commits dos casts e do hash, e isso foi registrado na ADR-013.

As demais lacunas foram confirmadas. Nenhum commit do histórico tem corpo de mensagem, então o `git log -p` mostra o que mudou, mas nunca o porquê.

**4. Origem das afirmações sobre produção no HLD:**

```text
Liste cada afirmação do HLD sobre o ambiente de produção (AWS, RDS, ElastiCache,
balanceador, bucket). Para cada uma, indique a fonte (código ou rastro) e a data
do registro.

Regra: afirmação que vem só de rastro precisa estar marcada como rastro e datada.
Corrija as que não estiverem e liste o que foi alterado.
```

Resultado: o HLD já separava desenvolvimento (código) de produção (rastro), mas RDS e ElastiCache estavam sem data, e o risco do `TrustProxies` supunha um balanceador ainda ativo, informação que vem só de rastros de 2021 e 2022. As duas linhas foram corrigidas.

### Critério da revisão cética

Antes da publicação, cada ADR foi revisada com este critério, que define o que conta como prova. Os erros 4 e 5 da tabela abaixo saíram dessa revisão:

```text
Revise cada ADR como avaliador cético: para cada frase que afirma um motivo, alternativa ou
consequência, aponte o trecho da fonte que a sustenta. O que não tiver trecho vira Needs Input.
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
