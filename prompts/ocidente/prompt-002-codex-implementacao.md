# Prompt 002 - Codex - Implementação

## Modelo

Codex no VS Code, eixo Ocidente.

## Objetivo

Implementar o plano aprovado como site estático pronto para GitHub Pages.

## Prompt completo

```text
PLEASE IMPLEMENT THIS PLAN:
# Plano: Desafio Lógica com LLMs em GitHub Pages

## Resumo
Criar uma entrega estática em português, pública e pronta para GitHub Pages, com um portal inicial e duas apresentações HTML: **Ocidente/Codex** completa agora e **Oriente/Qwen** iniciada como template para receber respostas reais do LM Studio. A documentação vai evidenciar prompts, iterações, ajustes, possíveis erros/alucinações e comparação final entre modelos.

## Estrutura Do Projeto
- `index.html`: portal inicial com navegação para todas as áreas.
- `assets/site.css`: estilo compartilhado do portal, documentação, prompts e comparação.
- `ocidente/index.html` e `ocidente/styles.css`: apresentação completa feita com Codex.
- `oriente/index.html` e `oriente/styles.css`: template da apresentação Qwen, com marcações claras de “a preencher com resposta real”.
- `documentacao/index.html` e `processo.md`: documentação geral exigida pelo PDF.
- `prompts/index.html`, `prompts/ocidente/` e `prompts/oriente/`: biblioteca de prompts em ordem.
- `comparacao/index.html`: página final comparando Codex e Qwen.
- `README.md`: instruções de abertura local, publicação no GitHub Pages e descrição da entrega.

## Conteúdo E Comportamento
- A apresentação Ocidente terá slides/seções navegáveis sobre lógica de programação: variáveis, tipos, estruturas de controle, funções, recursão, estruturas de dados básicas e noções de complexidade.
- O panorama de linguagens incluirá Java, Haskell, Python, Rust, TypeScript e Mojo, cada uma com: o que é, para que serve, exemplos reais de uso e curiosidades verificáveis.
- A área Oriente terá o mesmo formato visual, mas só receberá conteúdo definitivo após prompts reais no Qwen local.
- Cada prompt será registrado em arquivo próprio com: número, data, modelo, objetivo, prompt completo, resumo da resposta, aproveitamento, erros/limitações, ajustes feitos e próxima iteração.
- A comparação final avaliará estilo de resposta, clareza, precisão, profundidade, possíveis alucinações, utilidade para montar slides e sensação de uso.

## Fluxo De Implementação
- Primeiro criar portal, estrutura de pastas e páginas-base.
- Depois preencher a apresentação Ocidente completa com conteúdo didático e visual colorido.
- Em seguida criar documentação e prompt log do Codex a partir deste processo.
- Depois preparar o roteiro de prompts para Qwen no LM Studio.
- Quando as respostas reais do Qwen existirem, transformar o material oriental em HTML e atualizar comparação final.
- Por fim inicializar Git, criar repositório público e publicar via GitHub Pages na branch `main`.

## Testes E Aceite
- Abrir `index.html` localmente e validar todos os links internos.
- Conferir leitura em desktop/notebook e responsividade básica em tela menor.
- Verificar que não há dependências externas obrigatórias.
- Revisar se todos os critérios do PDF aparecem na entrega: duas versões, HTML, conteúdo técnico, documentação do processo e comparação crítica das LLMs.
- Validar fatos técnicos, principalmente curiosidades e Mojo; qualquer ponto incerto deve ficar marcado como “revisar”.

## Assumptions
- O repositório será público para facilitar acesso no notebook da empresa.
- A versão Ocidente/Codex será a primeira entrega completa.
- A versão Oriente/Qwen não terá conteúdo inventado; será preenchida só com saída real do modelo local.
- O visual será colorido didático, limpo e próprio para apresentação oral.
- A publicação final usará GitHub Pages a partir da raiz do projeto.
```

## Resposta objetiva do Codex

Criação do portal, apresentação Ocidente em slides, template Oriente, páginas de
documentação, prompts, comparação e README. A publicação no GitHub depende de
autenticação válida no GitHub CLI.

## Aproveitamento

Usado como base direta para implementação.

## Erros ou limitações possíveis

- A página Oriente ainda é template, não apresentação final.
- A comparação final ainda depende da execução real do Qwen.
- Alguns fatos de linguagem devem ser revisados antes da fala final, especialmente
  Mojo por estar em evolução.

## Próxima iteração

Rodar Qwen local no LM Studio, salvar resposta e atualizar Oriente/comparação.
