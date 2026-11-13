# Projetos (fatos conferidos)

## Day UP

https://dayup.biigstudio.com.br · https://github.com/joaopedro-ssilva/DayUP · código local em `C:\Users\joaopedro\Documents\DevFiles\DayUP-Gitlab` (com memória própria no Claude Code).

- App de rotina com score diário de 0 a 100, histórico estilo histórico de partidas, streak, consistência e tendência de 14 dias.
- FastAPI, SQLAlchemy, Alembic, PostgreSQL, Redis (sessões e rate limit), React. Docker Compose numa VM ARM Always Free da Oracle Cloud, Caddy com HTTPS automático, banco e Redis sem porta exposta, backup diário. ~350 MB de RAM.
- 85 testes com pytest; CI no GitHub Actions com ruff, pytest contra PostgreSQL 16 e Redis 7 reais e build do front.
- Segurança: sessão no servidor com cookie HttpOnly, Argon2, CSRF double-submit, rate limit via Redis, 422 sem ecoar input, login com tempo constante (hash fictício), revogação de sessões ao trocar senha/e-mail.
- Bugs reais: ponto flutuante (77 x 78, conta passou para inteiros), peso da meta guardado por avaliação, servidor em UTC, proxy com mesmo IP para todos, 422 devolvendo a senha, toque duplo virando duas requisições, portas da Oracle.

## ADSClicker

https://adsclicker.biigstudio.com.br · https://github.com/joaopedro-ssilva/adsclicker

- Clicker em pixel art com os 8 professores de ADS. Next.js, TypeScript, PostgreSQL com Drizzle, Zod, Zustand, Vitest, Playwright.
- 95 skins, 42 cenários, 151 conquistas, ranking, save na nuvem. Em 14/10/2026: 271 jogadores, pico de 49 online, 118 turmas, 160 mi de cliques, prof_pablo em 2º.
- Arte gerada por pipeline: fila de prompts no Codex CLI e script em Node que converte em pixel art.

## Simulador de Entrevista com LLM

https://github.com/joaopedro-ssilva/simulator-entrevista-llm

- FastAPI + React. LLMs via OpenRouter com lista de 5 modelos gratuitos de provedores diferentes (fallback automático), retry com backoff em 429/5xx, streaming token a token, 5 perguntas, avaliação final em JSON (nota 0 a 10, pontos fortes e a melhorar) com temperatura 0.3, `response_format` json e parse defensivo (json.loads, recorte do primeiro `{` ao último `}`, fallback de texto).

## CNN-Api

https://github.com/joaopedro-ssilva/CNN-Api. API em Node.js que roda inferência de uma CNN em PyTorch num worker Python (classifica cartas de baralho) e devolve classe e probabilidades. Saiu do CV de IA a pedido do João. Pendente: se ele treinou o modelo.

## Ideias de projeto

- Pipeline de dados de anúncios (Meta Ads/Google Ads) dos clientes da BiiG, com Airflow, dbt, testes de qualidade de dados e carga incremental na VM da Oracle.
- Dados abertos de CNPJ da Receita Federal com PySpark (volume).
- Insights semanais com IA no Day UP: RAG com pgvector + LangChain, fila, observabilidade, avaliação. Fecha as lacunas de vagas de IA (RAG, LangChain, banco vetorial).
