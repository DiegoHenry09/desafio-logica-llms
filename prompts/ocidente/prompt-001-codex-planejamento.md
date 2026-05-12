# Prompt 001 - Codex - Planejamento

## Modelo

Codex no VS Code, eixo Ocidente.

## Objetivo

Interpretar o PDF do desafio, estruturar a entrega e decidir como tratar a
versão Oriente/Qwen sem inventar conteúdo.

## Prompt completo

```text
Importante. como to fazendo pelaas minhas llm particular, precisamos subir o resultado no github para apresentação e conseguir abrir pelo notebook da empresa.

Vamos começar a estruturar as pastas conforme os criterios e regras apresentadas no conteudo do pdf.

Quero que voce preste atenção nos detalhes e me ajude a arquitetar isso como apresentação conforme mencionado no pdf. e seu papel é nao me deixar esquecer nenhum ponto importante.

Importante saber como vamos tratar a llm oriental. tenho uma Localmente no meu lm studio, modelo -> Qwen.

Você vai me ajudar a criar uma apresentação HTML para um desafio de trainee.

Contexto:
Preciso entregar uma apresentação em HTML sobre lógica de programação e panorama de linguagens. Esta será a versão "Ocidente", feita com apoio do Codex no VS Code.

Requisitos do conteúdo:
- Explicar lógica de programação de forma didática.
- Cobrir conceitos fundamentais:
  - variáveis
  - tipos
  - estruturas de controle
  - funções
  - recursão
  - estruturas de dados básicas
  - noções de complexidade
- Criar um panorama de linguagens com pelo menos um representante de cada família:
  - OO clássicas: Java
  - Funcionais: Haskell
  - Scripting: Python
  - Sistema: Rust
  - Web/mobile: TypeScript
  - Emergentes/nicho: Mojo
- Para cada linguagem, explicar:
  - o que é
  - para que serve
  - curiosidades reais
- A apresentação deve ser visualmente bonita, clara e fácil de apresentar.
- Use HTML e CSS simples, sem dependências externas obrigatórias.
- Estruture em slides navegáveis ou seções bem separadas.
- Crie também um arquivo processo.md documentando:
  - prompts usados
  - número de iterações
  - erros/alucinações possíveis
  - sensação de trabalhar com o Codex

Importante:
Não invente fatos duvidosos. Se algum ponto parecer incerto, marque como algo a revisar. Priorize clareza, conteúdo correto e design limpo.

Crie os arquivos dentro da pasta:

Para atender a documentação e os requisitos eu quero paginas para cada cenario.

Exemplo: quero uma pagina da documentação e nisso vai ficar uma pasta na ide e essa pasta é um documento para apresentação de forma de frontend.

e para os prompt quero uma pagina e uma pasta para isso. Quero que voce sempre pegue o prompt e jogue preencha essa pasta. "prompt 1" conteudo. e o retorno da llm objtivo de como ela preencheu. tipo os handoff que venho trabalhando.

Se ficou algum detalhe que nao respondi e que voce tenha duvida me acione.
```

## Resposta objetiva do Codex

O Codex leu a estrutura local, extraiu o conteúdo do PDF e confirmou que o
desafio pedia duas apresentações em HTML, uma Ocidente e uma Oriente, além de
documentação curta do processo. Propôs um repositório único com portal inicial,
Ocidente completo e Oriente preparado para Qwen.

## Aproveitamento

Plano aprovado com ajuste do usuário: usar repositório único público, GitHub
Pages, apresentação Ocidente agora e Qwen depois com resposta real.

## Erros ou limitações possíveis

Nenhum conteúdo final foi produzido nesta etapa. O principal risco era arquitetar
o Oriente como se já houvesse resposta real do Qwen; isso foi evitado.

## Próxima iteração

Implementar a estrutura de arquivos, HTML/CSS e documentação.
