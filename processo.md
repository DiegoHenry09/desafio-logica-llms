# Processo - Desafio Lógica com LLMs

## Contexto

Entrega criada para o desafio de trainee sobre lógica de programação e panorama
de linguagens. O PDF pede duas apresentações em HTML feitas com LLMs diferentes:
uma do eixo Ocidente e outra do eixo Oriente.

Neste repositório:

- Ocidente/Codex: apresentação completa implementada no VS Code.
- Oriente/Qwen: apresentação didática criada a partir da resposta real do Qwen
  local no LM Studio, com revisão humana e seção crítica.
- Portal: navegação para apresentações, documentação, prompts e comparação.
- Fase 2: a área `bancos-de-dados/` preserva esta entrega e adiciona o desafio
  sobre famílias de bancos de dados com documentação própria.

## Iterações

Total até esta versão: 6 iterações principais.

1. Planejamento: leitura do PDF, definição da arquitetura e decisão de manter um
   repositório único.
2. Implementação: criação dos arquivos HTML/CSS, documentação, prompts e página
   de comparação.
3. Execução local do Qwen: geração de roteiro textual com o modelo
   `qwen/qwen3.5-9b` no LM Studio.
4. Revisão crítica do Qwen: identificação de erros factuais e afirmações
   inseguras.
5. Integração: transformação da versão Oriente em apresentação didática corrigida
   com auditoria do processo real.
6. Lapidação visual e conteúdo comparativo: compactação do front para apresentação,
   registro do print do estado anterior como evidência de correção e inclusão de
   comparações 2 vs 2 entre linguagens.

## Prompts usados

Os prompts estão registrados em:

- `prompts/ocidente/prompt-001-codex-planejamento.md`
- `prompts/ocidente/prompt-002-codex-implementacao.md`
- `prompts/oriente/prompt-001-qwen-roteiro.md`
- `prompts/oriente/prompt-002-qwen-revisao.md`
- `prompts/oriente/prompt-003-qwen-codigo.md`

## Setup Qwen local

- Modelo: `qwen/qwen3.5-9b`.
- Ambiente: LM Studio.
- Contexto: 15000.
- Memória observada: 10.37 GB / 32 GB.
- Configuração: sem ajustes customizados.
- Referências enviadas: PDF dos requisitos e pasta do projeto.

## Erros, alucinações e pontos de atenção

- Fatos sobre linguagens podem parecer estáveis, mas detalhes de versão e
  ecossistema mudam. Mojo recebeu marcação especial por ser mais recente e estar
  em evolução.
- A LLM tende a organizar bem, mas pode preencher lacunas com confiança excessiva.
- A versão Oriente usa saída real do Qwen, mas o conteúdo didático foi corrigido
  antes de entrar como aula.
- O Qwen atribuiu Mojo à Meta; a correção registra Modular como origem correta e
  mantém o erro na seção crítica.
- A origem de Haskell foi tratada como esforço acadêmico/comunitário, evitando
  reduzir a linguagem a uma universidade.
- Python/Monty Python foi tratado como fato documentado oficialmente, não teoria.
- Rust foi explicado por ownership e borrow checker, evitando a ideia de
  gerenciamento manual no sentido de C/C++.
- Não há afirmação de que Codex ou Qwen sejam “mais precisos” ou “alucinem menos”
  sem benchmark.

## Ajustes visuais e didáticos finais

- O print do portal anterior foi preservado em
  `assets/evidencias/portal-antes-ajuste.png` e exibido na documentação como
  evidência do ajuste de correção visual.
- O problema identificado foi excesso de escala no H1, pouca compactação entre
  texto e componente visual e rolagem maior do que o necessário para apresentação.
- A correção reduziu a escala de títulos, compactou o diagrama de lógica, diminuiu
  espaçamentos e deixou os botões de navegação dos slides no lado direito.
- A apresentação passou a incluir comparação 2 vs 2 entre linguagens:
  Python vs Java, Rust vs TypeScript e Haskell vs Mojo, sempre com cenário em que
  uma é melhor e pelo menos um ponto contra em relação à concorrente.

## Sensação de trabalhar com o Codex

Usei o Codex, o famoso ChatGPT, como uma LLM agêntica dentro do VS Code. A versão
utilizada foi a 5.5 em modo Extra High. A experiência de uso foi muito boa.

Meu primeiro prompt já trouxe o PDF de referência, o contexto do que eu queria,
as regras do desafio e os requisitos que precisavam aparecer na entrega. Em
poucos ciclos, cerca de dois a três prompts principais, o Codex entendeu o
objetivo, sugeriu caminhos de arquitetura, propôs como organizar as pastas e
montou a base da apresentação.

Os meus retornos durante o processo foram mais de direção e curadoria do que de
reinício. Pedi para ajustar o plano, separar melhor Ocidente e Oriente, tratar o
Qwen como uma apresentação didática com camada crítica, transformar a página de
prompts em uma simulação de chat e deixar a documentação mais honesta. O Codex
acompanhou esses pedidos e editou os arquivos diretamente.

A sensação geral foi muito positiva. Ao mesmo tempo, ficou claro que, como toda
LLM, ela ainda precisa de um usuário crítico. Especialmente em front-end, a base
sai funcional e organizada, mas o visual precisa de lapidação: hierarquia,
respiro, leitura, responsividade e intenção de apresentação. Mesmo assim, para
estruturar e acelerar uma entrega desse tipo, o trabalho foi muito bom.

Frase final sobre o Codex: foi ótimo. Muito bom.

## Sensação de trabalhar com o Qwen local

Usei o Qwen como uma LLM local, dependendo da capacidade da minha própria
máquina. O ambiente estava rodando com uma RTX 4070 Ti, 32 GB de RAM, 12 GB de
VRAM e um processador Intel de 15ª geração. A experiência foi boa dentro desse
contexto: o modelo me atendeu, recebeu prompts e arquivos de referência e
conseguiu estruturar uma resposta para o desafio.

Ao mesmo tempo, a experiência foi mais parecida com um chat tradicional do que
com um agente de desenvolvimento. Eu mandava um prompt, passava um arquivo ou
contexto e ele estruturava algo determinado. Para organizar ideias, criar roteiro
e revisar a própria resposta, ele foi útil.

O limite apareceu quando a tarefa ficou mais técnica, principalmente ao pedir
código. Por ser um modelo menor do que os modelos de ponta pagos do mercado, a
experiência de escrever código não foi boa: a resposta ficou longa, encontrou
limites de contexto e exigiria muita revisão. Modelos mais potentes e pagos
parecem mais confiáveis e úteis para esse tipo de execução técnica.

Meu resumo sobre o Qwen local: bom e útil para tarefas específicas, interessante
por rodar no meu próprio hardware, mas limitado para código e para entregas que
exigem alta confiança sem muita revisão humana.

## Veredito final do autor

- Minha experiência com Codex: muito boa. Ele funcionou como parceiro agêntico,
  leu o contexto, estruturou a entrega, sugeriu arquitetura e editou arquivos no
  VS Code.
- Minha experiência com Qwen local: boa para uma LLM rodando no meu próprio
  hardware. Foi útil como chat para estruturar conteúdo, mas limitada para código
  e menos confiável que modelos pagos maiores.
- O que eu aprendi comparando os dois modelos: Codex foi melhor para executar e
  organizar o projeto; Qwen foi útil para gerar material base e mostrar, na
  prática, onde uma LLM local pode acertar e errar.
- Meu veredito final sobre usar LLMs neste desafio: LLM acelera muito, mas não
  substitui direção humana. O valor aparece quando a pessoa usa a IA para pensar,
  revisar e construir com consciência, não como atalho cego.

## Checklist de entrega

- [x] HTML estático.
- [x] Apresentação Ocidente/Codex completa.
- [x] Apresentação Oriente/Qwen com conteúdo corrigido e auditoria.
- [x] Documentação de processo.
- [x] Prompts em ordem.
- [x] Comparação crítica baseada no processo observado.
- [x] Preparação para GitHub Pages.
- [x] Executar Qwen local no LM Studio.
- [x] Atualizar apresentação Oriente com saída real revisada.
- [x] Completar comparação final sem benchmark indevido.
- [ ] Publicar no GitHub Pages.

## Fontes de validação usadas

- Oracle Java documentation: https://www.oracle.com/java/technologies/introduction-to-java.html
- Haskell.org: https://www.haskell.org/
- Python docs: https://docs.python.org/3/tutorial/appetite.html
- Rust language site: https://www.rust-lang.org/
- Rust Book ownership: https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html
- TypeScript 1.0 announcement: https://devblogs.microsoft.com/typescript/announcing-typescript-1-0/
- Modular Mojo manual: https://docs.modular.com/mojo/manual/


## Correções inspiradas pela avaliação da fase 2 para a fase 1

A mesma crítica aplicada ao portal de bancos foi reaplicada à primeira versão do primeiro desafio: a home e a apresentação de lógica não poderiam depender apenas de navegação bonita. Precisavam ensinar mais antes do clique.

Correções aplicadas:

- A home recebeu a seção `Lógica em uma tela`, com fundamentos, quando usar e quando evitar.
- A home recebeu resumo de linguagens em contexto, com família, ecossistema, onde brilha e anti-padrão.
- A apresentação `ocidente/index.html` recebeu slides de matriz rápida, decisão de linguagem e riscos de LLM em lógica.
- Foram registrados alertas sobre código didático que não roda, complexidade inventada e recomendação de linguagem por moda.
