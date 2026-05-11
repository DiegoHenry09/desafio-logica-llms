# Prompt 003 - Qwen - Tentativa De Código

## Modelo

Qwen local no LM Studio: `qwen/qwen3.5-9b`.

## Objetivo

Pedir ao Qwen que gerasse os códigos HTML com os pontos levantados.

## Prompt bruto

```text
Quero que voce gere os codigos em html com todos os pontos que voce trouxe para eu apresentar
```

## Resposta bruta resumida

O Qwen começou a gerar uma estrutura de arquivos, portal principal, CSS e uma
apresentação usando Reveal.js. A resposta ficou extensa e, segundo observação do
usuário, estourou limites de tokens/contexto.

## Trecho representativo

```html
<a href="ocidente/index.html">Ocidente/Codex</a>
<a href="oriente/index.html">Oriente/Qwen</a>
<a href="comparacao/index.html">Comparação</a>
```

## Resultado esperado do trecho

Essas três linhas criam links de navegação para o usuário abrir a apresentação
Ocidente, a apresentação Oriente e a comparação final, desde que os arquivos
existam nos caminhos indicados.

## Falhas observadas

- Sugeriu Reveal.js, criando dependência externa, enquanto a entrega desejada era
  estática e simples.
- A geração longa de código não foi adequada para o contexto do modelo local.
- O material foi tratado como evidência do processo, não como base técnica final.
