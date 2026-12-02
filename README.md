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
9. **Rodadas de conferência** contra os critérios de aceite, cada uma disparada por um prompt do autor (seção seguinte), com correções antes de cada publicação.

## Prompts

O enunciado funcionou como especificação: formato, critérios de aceite e restrições. A condução foi feita em rodadas, e cada rodada começou com um prompt do autor. Os prompts estão com a redação revisada; o conteúdo de cada pedido foi mantido.

### Prompts do autor

**1. Abertura.** O enunciado foi colado na íntegra e adaptado como especificação:

```text
<enunciado do desafio colado na íntegra>

O fork já está criado em https://github.com/calinepatriota/mba-ia-desafio-arqueologia-de-decisoes.
Use o enunciado acima como especificação e produza a entrega completa no fork.
```

Resultado: leitura dos rastros, do histórico e do código, rascunho das 15 ADRs, auditoria por script, índice, HLD, C4 e README.

**2. Primeira conferência contra os critérios de aceite:**

```text
A entrega está de acordo com o que o enunciado pede? Confira cada critério de aceite
e aponte o que ainda falta.
```

Resultado: nova checagem de metadados, seções, hashes, caminhos, compilação do PlantUML e restrições. Apontou que o trabalho ainda não estava publicado e que esta seção de prompts estava fraca.

**3. Revisão e publicação:**

```text
Ajuste o que for necessário para atender aos critérios e, em seguida, faça o push na main.
```

Resultado: revisão cética de cada ADR com o critério da revisão cética (abaixo). Encontrou os erros 4 e 5 da tabela de erros e publicou na `main`.

**4. Segunda conferência, com o enunciado colado de novo:**

```text
Analise o que o enunciado abaixo solicita e verifique se o projeto publicado está de acordo.

<enunciado colado na íntegra>
```

Resultado: conferência no clone publicado das 10 seções do HLD, dos containers do compose contra o C2, da tecnologia em cada relação do C2, do `!include` nos três níveis, de menções a tecnologias extintas e das seções deste README.

**5. Correção do critério que ficou fraco:**

```text
Corrija o ponto que não está atendido: o requisito 5, README.
```

Resultado: esta seção, reescrita com os prompts de cada rodada e o que cada um produziu.

**6. Busca de evidência para cada lacuna:**

```text
Para cada marcação Needs Input nas ADRs, procure no git log -p e nos rastros alguma
evidência que tenha passado despercebida. Mostre o trecho encontrado ou confirme que
a lacuna continua.
```

Resultado: das 29 marcações, nenhuma pôde ser resolvida, mas a busca trouxe três fatos:

- o diff de `23ac85a` mostra o que a troca do MinIO pelo S3Mock eliminou (o contêiner que criava o bucket e o volume), o que estreitou a lacuna da ADR-011;
- a primeira menção a uma ida para a AWS é de 2020-02-12, mais de um ano antes da migração, e entrou no contexto da ADR-010;
- a ata de 2022-05-20 diz que a criptografia está em produção "desde 17/05", data posterior aos commits dos casts e do hash, e isso foi registrado na ADR-013.

As demais lacunas foram confirmadas. Nenhum commit do histórico tem corpo de mensagem, então o `git log -p` mostra o que mudou, mas nunca o porquê.

**7. Origem das afirmações sobre produção no HLD:**

```text
Liste toda afirmação do HLD sobre produção (AWS, RDS, ElastiCache, balanceador) e diga
se a fonte é o código ou um rastro, com data. O que vier só de rastro antigo deve
estar marcado como tal.
```

Resultado: o HLD já separava desenvolvimento (código) de produção (rastro), mas RDS e ElastiCache estavam sem data, e o risco do `TrustProxies` supunha um balanceador ainda ativo, informação que vem só de rastros de 2021 e 2022. As duas linhas foram corrigidas.

### Critério da revisão cética

Na rodada 3, a revisão das ADRs seguiu este critério, mais explícito sobre o que conta como prova:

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
