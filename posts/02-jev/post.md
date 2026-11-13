# #2 · Jev, a IA que não conversa

**Status:** rascunho aprovado em 01/10/2026, sem confirmação de publicação
**Imagem:** `3-jev-decisao.png` (1080×1350, estilo rascunho; fonte em `3-jev-decisao.html`, rough.js + Kalam). Os 92%/8% são exemplo e estão marcados assim.

## Texto (terceira versão, cenários de volume alto)

> Saiu em setembro uma IA que não escreve texto nenhum. Ela só toma decisão.
>
> Chama Jev, é da TypeSafe AI, startup de um ex-pesquisador da OpenAI. Você manda um texto e uma pergunta fechada (sim ou não, uma escolha entre opções ou uma nota) e ela devolve a resposta com a probabilidade de cada opção.
>
> O que me chamou atenção foram os números: resposta em até meio segundo e uns 4 centavos de dólar por milhão de tokens de entrada. Com esse preço dá pra colocar IA onde hoje a conta não fecha, que é onde o volume é absurdo.
>
> Fui ler sobre e os cenários que mais fizeram sentido pra mim:
>
> • Plataforma de vídeo: milhões de vídeos subindo por dia. Ela lê a transcrição e os comentários e responde se aquilo fere alguma regra, antes de ir pro ar.
> • Pagamentos: cada transação passa por um "isso parece fraude?" sem travar a compra.
> • Logs: milhões de linhas por hora e uma pergunta só, "isso é problema ou ruído?".
> • Agentes de IA: antes de cada ação do agente, um "pode executar?".
>
> Tem limite. Ela não explica o porquê da decisão, vai mal em conta e comparação de data, e pode escolher errado. Caso duvidoso continua indo pra uma pessoa.
>
> O nome vem de William Jevons, economista que em 1865 percebeu que o motor a vapor mais eficiente fez o consumo de carvão aumentar. A TypeSafe aposta que com decisão vai ser igual: ficou barato, vai ter em todo lugar.
>
> Ainda não testei, tá em acesso antecipado. Alguém aí já conseguiu acesso pra testar?
>
> #IA #Jev #TypeSafeAI #Backend #Automacao

## Notas

- Números (0,5 s; US$ 0,042 por milhão de tokens) vêm de matérias; "vai mal em conta e data" vem de uma fonte só (Brasil Acadêmico). Conferir no site oficial.
- O Jev lê texto, não vídeo: o cenário fala de transcrição e comentários.
- Fontes: Olhar Digital (17/09/2026), Brasil Acadêmico, ZimaSpace, Team4U.
- Histórico: 1ª versão (parse de JSON do simulador) rejeitada por ser técnica demais; 2ª com cenários pessoais (tráfego, eventos) trocada por cenários de escala a pedido do João.
- Ideia guardada para post técnico: o simulador de entrevista faz parse defensivo do JSON que os modelos gratuitos embrulham em texto.
