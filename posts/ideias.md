# Ideias de próximos posts (em ordem)

1. **Teste de carga do Day UP** (prometido no post #1): quantos usuários a VM grátis aguenta e onde quebra primeiro (banco, API ou memória).
2. Bugs curiosos para posts curtos: o servidor em UTC que gravava o check-in da noite no dia seguinte; o proxy que fazia todos os usuários terem o mesmo IP (rate limit bloquearia todos); a resposta 422 do FastAPI que devolvia a senha digitada; o toque duplo no celular virando duas requisições; portas da Oracle que precisam ser liberadas no painel e no firewall do sistema. (Quatro deles entraram no post #6.)
3. Sessão no servidor em vez de JWT (técnico).
4. Feature de IA no Day UP (insights semanais com LLM), quando existir. Roteiro: RAG com pgvector + LangChain, job em fila (SQS/RabbitMQ), observabilidade (OpenTelemetry + Grafana), avaliação das respostas.
5. O que gestão de tráfego ensinou sobre métricas de produto.
6. Estudo de caso da BiiG (pipeline de dados de anúncios), com permissão do cliente.
7. Geração Z e vários agentes em paralelo. Virada: o estudo de Stanford (Ophir, Nass e Wagner, 2009) mostra que quem vive alternando mídias é pior em multitarefa; trabalhar com vários agentes é dividir, delegar e revisar, mais perto de gestão. Pendente: se ele roda vários agentes em paralelo e quantos.
8. Harness técnico (texto guardado em `05-harness-workshop/post.md`, imagem `5-harness.png`).
9. Parse defensivo de JSON no simulador de entrevista (material em `02-jev/post.md`).
10. Ideia forte a qualquer momento: "X pessoas usando o Day UP há um mês e o que os dados mostraram" (precisa de usuários reais).
