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
