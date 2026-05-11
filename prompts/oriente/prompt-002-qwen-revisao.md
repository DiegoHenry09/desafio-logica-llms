# Prompt 002 - Qwen - Revisão Crítica

## Modelo

Qwen local no LM Studio: `qwen/qwen3.5-9b`.

## Objetivo

Pedir que o Qwen revisasse sua própria resposta sem defendê-la, apontando erros
factuais, exageros e afirmações inseguras.

## Prompt bruto

```text
Agora revise criticamente a sua resposta anterior.
Importante: identifique possíveis erros factuais, exageros ou afirmações inseguras. Em especial, revise:

a origem do Mojo;
a origem do Haskell;
a descrição de Rust;
a comparação entre modelos ocidentais e orientais;
qualquer afirmação sobre “mais preciso” ou “menos alucinações”. Não tente defender a resposta anterior. Quero uma revisão honesta. Depois, gere uma versão corrigida e mais segura do roteiro, mantendo entre 12 e 16 slides. Também inclua uma seção final chamada: "Erros encontrados na primeira resposta do Qwen" Nessa seção, liste:
o que estava errado ou inseguro;
por que precisava de correção;
como foi corrigido.
```

## Resposta bruta resumida

O Qwen reconheceu erros e inseguranças: Mojo não era da Meta, a origem de
Haskell estava mal atribuída, Rust tinha sido descrito de forma simplificada e a
comparação entre LLMs não tinha evidência. Também gerou uma versão revisada, mas
ainda manteve 20 slides.

## Aproveitamento

A revisão foi útil para localizar riscos reais, mas a versão final ainda exigiu
curadoria humana.

## Falhas observadas

- Corrigiu Haskell para Glasgow, mas isso ainda reduzia demais a origem da
  linguagem, que foi resultado de esforço acadêmico/comunitário.
- Chamou a origem do nome Python em Monty Python de “teoria comum”, embora a
  documentação oficial trate isso como fato.
- Continuou deixando rastros de comparação subjetiva entre modelos.
