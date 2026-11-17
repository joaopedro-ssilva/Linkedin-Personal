# #7 · O que o LangChain faz (aprendendo em público)

**Status:** texto final aprovado pelo João (17/11/2026), pronto para publicar.
**Imagem:** `7-langchain.png` (1080×1350, estilo Excalidraw da referência que o João mandou, fundo branco, emojis; fonte `7-langchain.html`): 🦜🔗 LangChain no centro com setas para troca de modelo, resposta no formato certo, seus dados (RAG) e ferramentas e agentes. Alternativa melhor se ele tiver: print real do agente (cobrindo dados do cliente).

## Texto final (versão do João, 17/11/2026)

> LangChain ainda vale a pena?
>
> Tô aprendendo LangChain, e o jeito mais fácil de explicar é que ele é a caixa de ferramentas em volta da IA.
>
> Quando você usa um modelo de IA direto pela API, você manda um texto e recebe um texto. Pra montar um produto em cima disso, falta muita coisa. O LangChain é uma biblioteca (em Python e JavaScript) que entrega essas peças prontas:
>
> • trocar de modelo sem reescrever o código (OpenAI, Anthropic, Gemini ou um modelo aberto, com a mesma interface)
> • receber a resposta no formato que o sistema precisa, tipo um JSON com campos definidos, em vez de texto solto
> • conectar a IA aos seus dados, como documentos ou o banco da empresa, pra ela responder com base neles (o famoso RAG)
> • dar ferramentas pra IA usar, como buscar na internet ou consultar uma API, que é a base dos agentes
>
> No dia a dia eu já uso Claude e Codex pra programar. O LangChain entra numa parte diferente, quando a IA passa a fazer parte do produto que eu tô construindo.
>
> Ainda tô no básico, mas já tô usando o quarto item num agente que mexe num sistema meu. Ele recebe um comando em linguagem natural e faz a alteração no sistema sozinho.
>
> O próximo passo é o terceiro item, usar o histórico de um app meu pra IA gerar um resumo da semana.
>
> Quem aí já usa LangChain? Vale a pena usar na visão de vocês?
>
> #LangChain #IA #Python #LLM

## Conferir antes de publicar

- "Pro meu caso tá valendo" e "Concordo" são a opinião que o post atribui a ele: confirmar. Se o agente usa LangGraph, citar.

- Exemplo do simulador saiu a pedido do João (17/11): ele usa Claude e Codex no dia a dia e diz que já aplica LangChain no que está desenvolvendo. Em 17/11 ele contou: usa num agente de IA que recebe comandos e faz alterações num sistema dele (provavelmente o da concessionária; não citar o cliente).
- Primeira versão (esqueleto técnico com antes/depois do parse) foi trocada por esta, mais informativa e menos técnica.
