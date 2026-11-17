# #7 · O que o LangChain faz (aprendendo em público)

**Status:** rascunho (17/11/2026). Depende do João fazer a mudança no simulador (trocar o parse defensivo de JSON pelo `with_structured_output` com Pydantic) e contar o que aconteceu.
**Imagem sugerida:** print do diff antes/depois do código do simulador.

## Texto (versão informativa, pedida pelo João)

> Tô aprendendo LangChain, e o jeito mais fácil que achei de explicar o que ele faz é esse: ele é a caixa de ferramentas em volta da IA.
>
> Quando você usa um modelo de IA direto pela API, você manda um texto e recebe um texto. Pra montar um produto em cima disso, falta muita coisa. O LangChain é uma biblioteca (em Python e JavaScript) que entrega essas peças prontas:
>
> • trocar de modelo sem reescrever o código: OpenAI, Anthropic, Gemini ou um modelo aberto, com a mesma interface
> • receber a resposta no formato que o sistema precisa, tipo um JSON com campos definidos, em vez de texto solto
> • conectar a IA aos seus dados, como documentos ou o banco da empresa, pra ela responder com base neles (o famoso RAG)
> • dar ferramentas pra IA usar, como buscar na internet ou consultar uma API, que é a base dos agentes
>
> Comecei pelo segundo item. No meu simulador de entrevista, eu tinha um monte de código só pra garantir que a IA devolvesse a nota no formato certo. Com o LangChain, eu descrevo o formato e ele cuida do resto.
>
> O próximo passo é o terceiro: usar o histórico de um app meu pra IA gerar um resumo da semana.
>
> Quem aí já usa LangChain? Vale a pena ou vocês preferem chamar a API direto?
>
> #LangChain #IA #Python #LLM

## Conferir antes de publicar

- "Comecei pelo segundo item" só vale se ele fez a mudança no simulador. Ajustar o parágrafo com o resultado real (se algum modelo gratuito do OpenRouter não aceitou saída estruturada, contar isso).
- Primeira versão (esqueleto técnico com antes/depois do parse) foi trocada por esta, mais informativa e menos técnica.
