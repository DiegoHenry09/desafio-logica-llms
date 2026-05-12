# Processo - Fase 2: Tipos de Bancos de Dados

## Contexto

Segunda fase adicionada ao mesmo projeto do desafio de Lógica com LLMs. A fase 1 foi preservada e a nova entrega ficou isolada em `bancos-de-dados/`.

## Correções após revisão humana

O autor revisou a primeira implementação e apontou quatro problemas importantes:

1. Havia muitos erros de português e palavras sem acentuação.
2. A página Oriente/Qwen foi simulada, o que não poderia acontecer.
3. Os prompts registrados estavam resumidos e não correspondiam ao prompt real enviado.
4. O conteúdo precisava ensinar melhor as diferenças, incluindo comparações 2 v 2 e evidências reais de sucesso e erro.

Correções feitas:

- HTMLs reescritos com acentuação e leitura melhor.
- Página Oriente/Qwen alterada para pendente de execução real, sem conteúdo atribuído falsamente ao modelo.
- Prompt real do autor registrado em `prompts/ocidente/prompt-001-codex-planejamento.md`.
- Conteúdo Ocidente ampliado com explicações por família, comparações 2 v 2 e evidências públicas.

## Entregáveis

- `bancos-de-dados/index.html`: portal da fase 2.
- `bancos-de-dados/ocidente/index.html`: apresentação Ocidente/Codex revisada.
- `bancos-de-dados/oriente/index.html`: área Oriente/Qwen pendente de execução real.
- `bancos-de-dados/documentacao/index.html`: checklist, correções, fontes e riscos de alucinação.
- `bancos-de-dados/prompts/index.html`: prompt real e registros do processo.
- `bancos-de-dados/comparacao/index.html`: comparação honesta, sem benchmark falso com Qwen.

## Evidências usadas

- GitLab, postmortem de incidente de banco de dados de 2017.
- Discord, publicação sobre armazenamento de trilhões de mensagens e migração Cassandra/ScyllaDB.
- Grafana Labs, orientação sobre alta cardinalidade em Prometheus.
- Elastic, material sobre alta cardinalidade e desempenho em Elasticsearch.

## Checklist

- [x] Duas áreas HTML mantidas: Ocidente completa e Oriente sem simulação.
- [x] Nove famílias de bancos cobertas.
- [x] Sete pontos obrigatórios por família cobertos na versão Ocidente.
- [x] Documentação do processo atualizada com os erros apontados.
- [x] Prompt real registrado.
- [x] Comparações 2 v 2 adicionadas.
- [x] Evidências reais adicionadas.

## Correções após avaliação técnica

Uma avaliação técnica posterior apontou que o portal raiz e o portal da fase de bancos ainda funcionavam mais como índice do que como material didático. A crítica principal foi correta: se o avaliador não clicasse nas páginas internas, aprenderia pouco sobre as nove famílias.

Correções aplicadas nesta rodada:

- O `index.html` raiz deixou de abrir apenas com lógica de programação e passou a apresentar o portal como duas fases: raciocínio lógico e arquitetura de dados.
- A home recebeu um fluxo visual de aplicação moderna: backend, Redis, PostgreSQL, search/vetor, OLAP e métricas.
- A home passou a trazer cards resumidos das nove famílias, para ensinar o essencial antes do clique.
- O `bancos-de-dados/index.html` recebeu matriz de decisão com modelo mental, caso de uso, antiuso e relação com IA.
- Foram adicionadas perguntas reais de engenharia: ACID, consistência eventual, tipo de consulta e custo operacional.
- Foram adicionadas lições aprendidas sobre vetor não substituir transacional, Prometheus não ser depósito infinito, NoSQL não ser escala mágica e search/vetor serem complementares.


## Correções após segunda avaliação técnica

A segunda avaliação reconheceu a evolução da home, mas apontou três lacunas ainda existentes na vitrine: anti-padrões, produtos de referência e linguagens/interfaces de consulta.

Correções aplicadas:

- Cards da home e do portal de bancos receberam produtos e interfaces em badges.
- Cada família passou a ter uma linha curta de anti-padrão/Quando evitar.
- A matriz de decisão recebeu colunas específicas de produtos e interfaces.
- O fluxo visual separou Time-Series de OLAP para não misturar telemetria em tempo real com análise histórica.
- Foi adicionado um alerta explícito sobre alucinação de LLMs em recomendações de bancos de dados.
