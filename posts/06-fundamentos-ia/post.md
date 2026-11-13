# #6 · Julgar output de IA: ainda precisa de fundamento?

**Status:** rascunho (12/11/2026)
**Imagem:** `6-fundamentos.png` (1080×1350, estilo rascunho; fonte `6-fundamentos.html`): "o código roda. mas tá certo?", output da IA com carimbo "roda", lupa "fundamentos" e os 4 bugs em post-its, rodapé "a IA escreve. quem julga ainda é você."

## Texto

> Se a IA escreve o código, ainda vale estudar fundamento? Pra mim, vale mais do que antes.
>
> Código gerado por IA quase nunca vem com erro de sintaxe. Ele roda, tem nome de variável bonito e parece certo. O problema é o código que funciona e tá errado, e esse só aparece pra quem sabe o que procurar.
>
> Num projeto meu, os bugs que mais me ensinaram foram desse tipo:
> • o erro de validação devolvia na resposta tudo o que o usuário digitou, inclusive a senha
> • atrás do proxy, todo usuário chegava com o mesmo IP, então o rate limit do login ia bloquear todo mundo de uma vez
> • o score dava 77 quando deveria dar 78. O culpado: o computador jura de pé junto que 0,1 + 0,2 é 0,30000000000000004
> • no celular, um toque duplo no botão virava duas requisições iguais
>
> Em todos, o código rodava e parecia certo. Pra pegar, precisei saber como funciona HTTP, rede, segurança, ponto flutuante e concorrência.
>
> Hoje, antes de aceitar o que um agente entrega, eu me pergunto: eu entendo as partes importantes da codebase? Os testes cobrem o caso de borda? O que acontece com dado errado, com dois usuários ao mesmo tempo, com o mesmo pedido chegando duas vezes?
>
> A IA mudou pra que serve o fundamento. Antes ele servia pra escrever o código. Agora serve pra julgar o código que outra coisa escreveu.
>
> Qual fundamento vocês acham que mais pesa na hora de revisar código de IA?
>
> #IA #CodeReview #Backend #Python #ClaudeCode

## Conferir antes de publicar

- Os quatro bugs são reais e do Day UP (o do fuso horário saiu a pedido do João, entrou o do toque duplo) (estão anotados no CLAUDE.md). O post **não** diz que foram gerados por IA, só que são do tipo que parece certo. Manter assim, a não ser que o João confirme que algum veio de código de agente.
- As perguntas do penúltimo parágrafo são sugestão; trocar pelo jeito real dele de revisar, se for diferente.
