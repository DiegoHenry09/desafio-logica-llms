# Desafio Lógica com LLMs

Entrega estática em HTML/CSS para o desafio de trainee sobre lógica de programação,
panorama de linguagens e comparação prática entre duas LLMs.

## Link principal

Depois de publicar no GitHub Pages, abra sempre pelo portal:

```text
https://diegohenry09.github.io/desafio-logica-llms/
```

O arquivo de entrada é `index.html`.

## O que a entrega contém

- `index.html`: portal inicial com navegação para todas as áreas.
- `ocidente/index.html`: apresentação Ocidente/Codex.
- `oriente/index.html`: apresentação Oriente/Qwen local.
- `documentacao/index.html`: documentação visual do processo.
- `prompts/index.html`: simulação de chat com prompts e respostas.
- `prompts/ocidente/`: prompts brutos usados com Codex.
- `prompts/oriente/`: prompts brutos e retornos reais do Qwen.
- `comparacao/index.html`: comparação final entre os processos observados.
- `processo.md`: registro textual das iterações, limitações e veredito.
- `referencia/desafio-logica-llms.pdf`: PDF de referência do desafio.

## Como apresentar

1. Abra o link do GitHub Pages.
2. Comece pelo portal inicial.
3. Acesse `Ocidente/Codex` para a apresentação construída com apoio do Codex.
4. Acesse `Oriente/Qwen` para a versão didática baseada no Qwen local.
5. Use `Documentação`, `Prompts` e `Comparação` para defender o processo.

## Como abrir localmente

Não há build, servidor ou dependências externas obrigatórias.

Abra `index.html` diretamente no navegador.

## Como publicar no GitHub Pages

Na raiz do projeto:

```bash
git init
git branch -M main
git add .
git commit -m "feat: add logic llm trainee presentation"
```

Crie um repositório público no GitHub e envie os arquivos. Com GitHub CLI:

```bash
gh repo create desafio-logica-llms --public --source=. --remote=origin --push
```

Depois habilite:

```text
Settings > Pages > Build and deployment > Deploy from a branch > main / root
```

O GitHub Pages desta entrega publica em:

```text
https://diegohenry09.github.io/desafio-logica-llms/
```

## Mensagem de entrega

Use o arquivo `mensagem-entrega.md` como modelo para enviar ao supervisor depois
de preencher os links finais do repositório e do GitHub Pages.

## Status

- Ocidente/Codex: pronto.
- Oriente/Qwen: pronto com saída real documentada e revisada.
- Prompts: registrados.
- Comparação: pronta, baseada no processo observado.
- GitHub Pages: preparado para publicar pela raiz do projeto.

## Observação importante

A versão Oriente preserva o material bruto do Qwen em `prompts/oriente/`, mas o
conteúdo didático foi corrigido antes de entrar na apresentação. Os erros do
modelo aparecem na seção crítica, não como aula final.
