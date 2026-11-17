# #7 · O que o LangChain faz (aprendendo em público)

**Status:** rascunho (17/11/2026).
**Imagem:** `7-langchain.png` (1080×1350, estilo Excalidraw da referência que o João mandou, fundo branco, emojis; fonte `7-langchain.html`): 🦜🔗 LangChain no centro com setas para troca de modelo, resposta no formato certo, seus dados (RAG) e ferramentas e agentes. Alternativa melhor se ele tiver: print real do agente (cobrindo dados do cliente).

## Texto (versão com pergunta no começo, 17/11/2026)

> LangChain ainda vale a pena ou é melhor chamar a API da IA direto?
>
> Tô aprendendo LangChain e fui atrás dessa resposta. Primeiro, o que ele faz. Quando você usa um modelo de IA direto pela API, você manda um texto e recebe um texto. O LangChain é uma biblioteca (em Python e JavaScript) que entrega pronto o que falta pra montar um produto em cima disso:
>
> • trocar de modelo sem reescrever o código: OpenAI, Anthropic, Gemini ou um modelo aberto, com a mesma interface
> • receber a resposta no formato que o sistema precisa, tipo um JSON com campos definidos, em vez de texto solto
> • conectar a IA aos seus dados, como documentos ou o banco da empresa, pra ela responder com base neles (o famoso RAG)
> • dar ferramentas pra IA usar, como buscar na internet ou consultar uma API, que é a base dos agentes
>
> Quem critica diz que ele adiciona camada demais, e que pra coisa simples a API direto resolve. Concordo: se é só mandar uma pergunta e mostrar a resposta, não precisa.
>
> Pro meu caso tá valendo. No dia a dia eu uso Claude e Codex pra programar, mas o LangChain entra quando a IA vira parte do produto. Já tô usando num agente que mexe num sistema meu: ele recebe um comando em linguagem natural e faz a alteração sozinho. O próximo passo é usar o histórico de um app meu pra IA gerar um resumo da semana.
>
> E vocês, usam LangChain ou chamam a API direto?
>
> #LangChain #IA #Python #LLM

## Conferir antes de publicar

- "Pro meu caso tá valendo" e "Concordo" são a opinião que o post atribui a ele: confirmar. Se o agente usa LangGraph, citar.

- Exemplo do simulador saiu a pedido do João (17/11): ele usa Claude e Codex no dia a dia e diz que já aplica LangChain no que está desenvolvendo. Em 17/11 ele contou: usa num agente de IA que recebe comandos e faz alterações num sistema dele (provavelmente o da concessionária; não citar o cliente).
- Primeira versão (esqueleto técnico com antes/depois do parse) foi trocada por esta, mais informativa e menos técnica.
