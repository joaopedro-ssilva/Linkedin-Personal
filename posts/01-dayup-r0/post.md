# #1 · Day UP em produção por R$ 0

**Status:** programado para segunda, 28/09/2026 (confirmar se saiu)
**Imagens:** `1-arquitetura-rascunho.png` (diagrama estilo Excalidraw) e `2-telas-do-app.png`
**Resultado:** (preencher: reações, comentários, visitas ao perfil, contatos de recrutador)

## Texto

> Coloquei um app no ar com frontend, backend, banco de dados e login, tudo numa VM gratuita.
>
> Custo de infraestrutura: R$ 0 por mês. (Só o domínio, que eu já pagava.)
>
> O app é o Day UP. Você cadastra suas metas (treino, estudo, sono…) com um peso para cada uma, marca no fim do dia o quanto se esforçou em cada meta e o dia vira um placar de 0 a 100. O histórico fica no estilo de histórico de partidas de jogo, com streak, consistência e tendência das últimas semanas. Começou como projeto da faculdade e eu decidi ir além da entrega: coloquei no ar como se fosse produção de verdade.
>
> Como ficou a infra:
> • uma VM ARM no Always Free da Oracle Cloud
> • tudo em Docker Compose: API em FastAPI, PostgreSQL, Redis e o front em React
> • Caddy na frente, gerando e renovando o certificado HTTPS sozinho
> • banco e Redis sem nenhuma porta aberta para a internet
> • GitHub Actions rodando 85 testes a cada push
>
> Coisas que só descobri fazendo:
> • deixar a regra de negócio numa função separada, longe da rota, salvou o projeto. Foi testando ela sozinha que achei os bugs de lógica.
> • o score dava 77 quando deveria dar 78. Culpa do ponto flutuante. Hoje a conta é feita com números inteiros.
> • cada avaliação guarda o peso que a meta tinha naquele dia. Sem isso, era só mudar uma meta que o histórico inteiro mudava junto.
>
> Hoje a stack inteira roda com uns 350 MB de RAM, mas ainda com poucos usuários. O próximo passo é um teste de carga para descobrir até onde essa VM grátis aguenta.
>
> O link do app e do código está nos comentários.
>
> E vocês, onde hospedam os projetos pessoais?
>
> #Python #FastAPI #Backend #Docker #OracleCloud

**Primeiro comentário:**
```
App: https://dayup.biigstudio.com.br
Código: https://github.com/joaopedro-ssilva/DayUP
```
