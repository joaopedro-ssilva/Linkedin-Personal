# #5 · Workshop "fábrica de software agêntica" + harness

**Status:** rascunho (10/11/2026). Versão escolhida pelo João: a focada nos aprendizados do workshop ("menos puxando saco pra mim").
**Imagem:** o diagrama do workshop ("A fábrica de software agêntica v2 · o loop"), com permissão e crédito do autor. O `5-harness.png` (fonte `5-harness.html`) fica guardado para um post técnico.

## Texto (versão aprendizados do workshop)

> Fui num workshop sobre [tema] e saí com esse diagrama: a fábrica de software agêntica. É o ciclo inteiro de desenvolvimento, da ideia até produção, com agentes em quase todas as etapas.
>
> O que eu levei de lá:
>
> • Tudo entra pela mesma porta. Pedido do CEO, ideia de produto, bug de usuário, alerta do monitoramento: tudo passa pela triagem. E o que acontece em produção volta pra fila, então o ciclo nunca fecha.
>
> • O humano continua no processo, só que em outro lugar: na discovery, na discussão da solução antes de começar e na validação final.
>
> • Tarefa pequena vai direto pra execução. Tarefa grande passa por pesquisa, plano e design doc antes de qualquer código.
>
> • Toda implementação vem com um contrato de verificação: o agente precisa provar que fez tudo o que foi pedido. Sem isso, revisar vira adivinhação.
>
> • Pelo diagrama, construir leva horas e revisar leva de minutos a horas. Ou seja, revisão passa a pesar tanto quanto escrever código.
>
> Já faço um pedaço disso nos meus projetos (bug simples vira PR sozinho e é revisado antes do merge), mas saí com vontade de organizar o resto do ciclo.
>
> Valeu, [quem deu o workshop], pelo conteúdo!
>
> Qual dessas etapas vocês acham mais difícil de passar pra um agente?
>
> #AgentesIA #IA #EngenhariaDeSoftware #ClaudeCode

## Versão técnica guardada (harness, para outro post)

> Agente = modelo + harness. Ultimamente tenho gastado mais tempo na segunda parte do que na primeira.
>
> Harness é tudo que fica em volta do modelo: o contexto que ele lê, as ferramentas que ele pode usar, o que confere se ele acertou e o que ele não pode fazer. O meu hoje tá mais ou menos assim:
>
> • Contexto: cada repositório tem um CLAUDE.md com a stack, os comandos de teste, as convenções e as decisões que ninguém mexe
> • Skills: instruções prontas pras tarefas que se repetem, tipo montar um site novo com peças que eu já tenho guardadas
> • MCPs: dão ferramentas pro agente, como ler ticket e abrir PR no GitHub, sem eu ficar copiando e colando
> • Plano antes do código: em tarefa grande, o agente propõe um plano e só mexe depois que eu aprovo
> • Permissões: ler arquivo e rodar teste é liberado. Push, deploy e apagar arquivo só com o meu ok
> • Paralelo: cada agente na sua branch com git worktree, pra um não atropelar o outro
>
> Bug simples eu nem peço mais. Abro o ticket, o agente pega, corrige numa branch e abre o PR sozinho. Esse PR passa pelo CI, com os testes de integração rodando contra um PostgreSQL e um Redis de verdade, e é revisado por outro agente e por mim antes do merge. Meu trabalho vira descrever bem o problema e revisar a solução.
>
> No fim, o que me deixa tranquilo em soltar o agente sozinho são os testes. Sem eles, eu ia ter que conferir cada linha.
>
> E aí, como tá o harness de vocês?
>
> #ClaudeCode #Codex #MCP #IA #HarnessEngineering

## Pendente

- Nome/tema do workshop, quem deu, permissão para usar o diagrama.
- Quais aprendizados foram de fato os do João (os cinco saíram do diagrama).
- Workflow: confirmados por ele contexto (CLAUDE.md), skills, MCPs e ticket→PR revisado; não confirmados: plano antes do código, permissões, worktrees, MCP do GitHub, quem revisa o PR. Não citar o nome do Day UP nem o número de testes (pedido dele).
- Fontes sobre harness: Atlan, Faros, Augment Code (dado da LangChain é de fonte secundária).
