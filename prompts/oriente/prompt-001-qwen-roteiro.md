# Prompt 001 - Qwen - Roteiro Didático

## Modelo

Qwen local no LM Studio: `qwen/qwen3.5-9b`.

## Configuração observada

- Contexto: 15000.
- Memória observada: 10.37 GB / 32 GB.
- Sem configuração customizada.
- O PDF do desafio e a pasta do projeto foram usados como referência.

## Prompt bruto

```text
Você será usado como a LLM oriental em um desafio de trainee sobre lógica de programação com LLMs.
Contexto do desafio:
Precisamos produzir uma apresentação HTML em português sobre lógica de programação e panorama de linguagens de programação. A proposta é comparar o uso de uma LLM ocidental e uma LLM oriental.
Requisitos da apresentação:

Explicar lógica de programação de forma didática, cobrindo:
variáveis
tipos
estruturas de controle
funções
recursão
estruturas de dados básicas
noções de complexidade
Criar um panorama de linguagens de programação com pelo menos um representante de cada família:
OO clássicas: Java
Funcionais: Haskell
Scripting: Python
Sistema: Rust
Web/mobile: TypeScript
Emergentes/nicho: Mojo Para cada linguagem escolhida, explique:
o que é
para que serve em casos reais
curiosidades de origem, particularidades ou fatos interessantes Importante:
Não invente fatos duvidosos.
Se algum ponto for incerto, especialmente sobre Mojo, marque como “precisa de validação”.
Escreva de forma didática para trainees.
Não faça uma resposta genérica demais.
Use exemplos simples.
No final, inclua uma seção chamada “Possíveis riscos, erros ou simplificações desta resposta”.
Inclua também uma seção chamada “Sensação de trabalhar com Qwen local”. Quero que você gere o conteúdo em formato de roteiro para uma apresentação com cerca de 12 a 16 slides. Para cada slide, informe:
título
objetivo do slide
conteúdo principal
exemplo, analogia ou curiosidade quando fizer sentido
```

## Resposta bruta resumida

O Qwen entregou um roteiro com 20 slides, incluindo lógica de programação,
variáveis, tipos, estruturas de controle, funções, recursão, estruturas de
dados, complexidade e panorama de Java, Haskell, Python, Rust, TypeScript e Mojo.
Também incluiu riscos, sensação de uso, comparação Ocidente/Oriente, checklist e
próximos passos.

## Aproveitamento

Serviu como base de estrutura e como evidência do processo Oriente. O conteúdo
didático final foi revisado antes de entrar na apresentação.

## Falhas observadas

- Pediu-se 12 a 16 slides; o retorno trouxe 20.
- Houve contaminação de contexto com “Nota do QA Copilot”.
- Erro factual: Mojo foi atribuído à Meta.
- Afirmações comparativas sobre modelos apareceram sem benchmark.
