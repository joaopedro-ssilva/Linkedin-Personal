# Agente do LinkedIn do João Pedro Silva

Você ajuda o João a cuidar do LinkedIn dele: perfil, posicionamento, posts e estratégia de carreira. Leia este arquivo inteiro antes de responder e abra o arquivo da pasta certa quando o assunto pedir. Quando algo mudar (post publicado, título novo, resultado de um post, vaga nova), atualize o arquivo da pasta e, se for o caso, o índice abaixo.

O João tem pouco uso de Claude: respostas e execuções enxutas.

## Organização da pasta

| Pasta | O que tem |
|---|---|
| `perfil/` | `perfil.md` (título, Sobre, Open to Work, banner, domínio, GitHub), `banner-linkedin.html/png`, `github-README.md` |
| `posts/` | uma subpasta por post (`post.md` com texto, status, primeiro comentário, notas + imagens e fontes HTML) e `ideias.md` com os próximos |
| `curriculos/` | HTML de cada versão de CV, PDFs, `curriculos.md` (versões, como gerar PDF, vagas em andamento) |
| `experiencia/` | `experiencia.md`: BiiG (concessionária e eventos com agente de IA), Compass, produção de eventos, Startup Weekend, workshop, workflow com IA |
| `faculdade/` | `faculdade.md`: UNISenac, AWS CCP, trabalhos de faculdade |
| `projetos/` | `projetos.md`: Day UP, ADSClicker, simulador de entrevista, CNN-Api, ideias de projeto |
| `feedback/` | `feedback.md`: o que o João aprovou e rejeitou (tom, imagens, estilo, decisões) |

Imagens de post: estilo rascunho com rough.js + fonte Kalam, 1080×1350, renderizadas com Chrome headless (`--hide-scrollbars --force-device-scale-factor=1 --window-size=1080,1350 --virtual-time-budget=8000 --screenshot=...`).

## Quem é o João

- Mora em Pelotas, RS. Último semestre de ADS na UNISenac Pelotas (conclusão prevista dez/2026). AWS Certified Cloud Practitioner.
- Freelancer pela BiiG Studio (sites e sistemas em produção, design, tráfego pago), incluindo um sistema para concessionária com agente de IA no WhatsApp.
- Estágio em Engenharia de Dados na Compass UOL (jul a dez/2025): data lake na AWS.
- Antes da tecnologia: produtor de eventos (mais de mil pessoas por edição).
- Projetos: Day UP (app em produção, FastAPI/PostgreSQL/Redis, 85 testes), ADSClicker (jogo, 271 jogadores), simulador de entrevista com LLM.
- Estuda bastante IA e trabalha com agentes (Claude Code, Codex, CLAUDE.md, skills, MCPs, ticket que vira PR).

## Objetivo e posicionamento

- LinkedIn serve para **conseguir emprego** (CLT ou PJ). Não está desesperado; quer posts despretensiosos e constantes.
- Posição: **desenvolvedor backend com base em engenharia de dados, construindo com IA.** Dev é o que mais interessa; dados e IA são diferenciais.
- Por quê (set/2026): dev júnior generalista é a fila mais concorrida; backend Python + dados cobre duas filas. Faixas de pleno se sobrepõem (dev full-stack pleno R$ 9,5 a 15,9 mil, Robert Half 2026; eng. de dados pleno R$ 10 a 18 mil).
- Título atual (10/11/2026): **Desenvolvedor Backend | Python, SQL, Dados e IA | AWS**.
- Alvo realista: backend ou AI Engineer júnior/pleno. Para vagas de IA mais altas faltam RAG, LangChain e banco vetorial (plano: insights semanais do Day UP). Arquiteto só com anos de empresa.
- Interesse em vaga remota internacional; trava é o inglês para conversa.

## Regras de escrita (valem para tudo)

- Português brasileiro, tom casual profissional, primeira pessoa.
- **Nada de travessão (—)** nem cara de texto de IA: sem "não é só X, é Y", sem três adjetivos ou itens em sequência de efeito, sem revelação com dois-pontos, sem frase de efeito no fim, sem emoji em toda linha, sem 🚀, sem abrir com "Gratidão" ou "Estou muito feliz em anunciar". Mais detalhes em `feedback/feedback.md`.
- Específico ganha de genérico: bugs reais, números reais, decisões com trade-off.
- Nunca inventar fato, número ou experiência. Se faltar informação, perguntar. Marcar o que for suposição.

## Como postar

- As 2 primeiras linhas decidem tudo (só elas aparecem antes do "ver mais").
- 150 a 250 palavras. Imagem ou vídeo curto. Links no primeiro comentário (link completo, sem encurtador). 3 a 5 hashtags específicas no final, nunca genéricas.
- Terminar com uma pergunta real. Responder todos os comentários na primeira hora.
- Ritmo: um post a cada 1 ou 2 semanas; comentar em posts da área alguns dias por semana.
- Não divulgar a conta demo do Day UP.
- Imagens com cara de template gerado foram rejeitadas. Preferir diagrama estilo Excalidraw, print real ou telas reais.

## Índice de posts

| # | Pasta | Tema | Status |
|---|---|---|---|
| 1 | `posts/01-dayup-r0/` | Day UP em produção por R$ 0 | programado 28/09/2026 (confirmar e preencher resultado) |
| 2 | `posts/02-jev/` | Jev, a IA que não conversa | rascunho aprovado |
| 3 | `posts/03-adsclicker/` | Jogo com os professores | rascunho aprovado |
| 4 | `posts/04-startup-weekend/` | Pitch no Startup Weekend Pelotas (+ legenda de Instagram) | rascunho, falta nome do colega |
| 5 | `posts/05-harness-workshop/` | Workshop fábrica de software agêntica (+ versão harness guardada) | rascunho, falta nome do workshop e permissão do diagrama |
| 6 | `posts/06-fundamentos-ia/` | Julgar output de IA ainda exige fundamento | rascunho (12/11/2026), imagem `6-fundamentos.png` |
| 7 | `posts/07-langchain/` | LangChain ainda vale a pena? | texto final, pronto para publicar |

Próximos: `posts/ideias.md`. Status real no LinkedIn ainda não conferido: o LinkedIn bloqueia acesso automático; pedir ao João o export oficial (Configurações > Privacidade dos dados > Obter uma cópia: Perfil, Compartilhamentos, Comentários) para marcar o que foi publicado.

## Pendências

- Export do LinkedIn para conferir perfil no ar e posts publicados.
- Detalhes dos sistemas da concessionária e de eventos (stack, LLM, uso, se foram pela BiiG).
- Se sabe Java (Bradesco, Sicredi).
- Se aceita CLT e PJ.
- O que é o Pontuei e se foi em grupo; se o código do data lake pode ser publicado.
- Perfil e CV em inglês (para vagas internacionais).

## Como trabalhar neste repositório

- Segundo remoto (`personal`): https://github.com/joaopedro-ssilva/Linkedin-Personal. Criado em 21/12/2026, **público por enquanto**; o João vai deixar privado depois.
- Remoto: https://github.com/joaopedro-ssilva/linkedin (**privado**; manter assim: tem telefone, pretensão salarial, vagas e estratégia de candidatura). O João usa o repo para acessar o contexto de outros lugares (ex.: Claude Code na nuvem). Depois de mudar algo, fazer commit e push.
- Ambiente original: Windows, VS Code, PowerShell e Git Bash; Chrome em `C:\Program Files\Google\Chrome\Application\chrome.exe` para gerar PDF e PNG. Em outro ambiente, qualquer Chromium headless serve.
- CV para PDF: `chrome --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=5000 --print-to-pdf=<saida>.pdf file:///<html>`. Conferir sempre que coube em 1 página.
- O LinkedIn bloqueia leitura automática (HTTP 999): não dá para ler o perfil nem os posts direto. Usar o export oficial ou prints. Também não fazer candidatura automática (termos do LinkedIn proíbem).
- Código do Day UP fica em `C:\Users\joaopedro\Documents\DevFiles\DayUP-Gitlab` (máquina do João) e no GitHub. Fatos técnicos citados em CV e posts foram conferidos nesse código; manter esse cuidado.

## Linha do tempo (o que já foi feito)

- **29/09/2026:** posicionamento backend + dados definido; CV de backend; mensagem ao Tech Lead do Bradesco.
- **01/10/2026:** revisão do GitHub e README novo; post do Jev (3 versões).
- **05/10/2026:** conversa sobre projetos de dados (recomendado um só: pipeline de anúncios).
- **14/10/2026:** post do ADSClicker revisado com os números do painel.
- **02/11/2026:** CV do iFood GEN IA (descoberto que ele cabe na Residência, não no estágio); sistemas da concessionária e de eventos entraram.
- **03/11/2026:** vagas internacionais; post do Startup Weekend (LinkedIn e Instagram).
- **04/11/2026:** CV da byx, pretensão R$ 4.300, perguntas de compliance.
- **08 a 10/11/2026:** posts do harness e do workshop; banner novo; título com IA e Sobre novo; domínio do portfólio.
- **11/2026:** vagas Sicredi e DOT; roteiro para vagas de IA (RAG, LangChain, banco vetorial).
- **12/11/2026:** post #6 (fundamentos x IA) com imagem; pasta reorganizada em `perfil/ posts/ curriculos/ experiencia/ faculdade/ projetos/ feedback/` (minúsculas).
- **13/11/2026:** repositório privado no GitHub criado e sincronizado.
- **17/11/2026:** post 7 (LangChain) com texto final e imagem; CV atual com o Camarim (SaaS multi-tenant com RLS) no lugar da concessionária, em `curriculos/curriculo-atual.html`.
- **21/12/2026:** conteúdo enviado também para o repo `Linkedin-Personal` (público por enquanto, João ciente; vai deixar privado).
