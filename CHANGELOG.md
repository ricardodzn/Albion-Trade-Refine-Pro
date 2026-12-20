# Changelog

Todas as alterações à aplicação e ao repositório, da mais recente para a mais antiga.
Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) · versões [SemVer](https://semver.org/lang/pt-BR/).

## [Por lançar]

## [1.3.1] — 2026-12-20

### Corrigido
- **Plurais:** o Painel, a Lista de compras, os alertas inteligentes, os avisos de ordens, a Criação e o GPS de viagem deixam de escrever «ultrapassada(s)», «cidade(s)», «aviso(s) novo(s)», «unidade(s)», «fabrico(s)» e «viagem(ns)», as mensagens sobre o histórico e as previsões («só 1 dia de histórico»), as explicações da Ilha («2 lotes», «1 casa», «3 dias extra», «Fica 1 lote livre») e a leitura do Quadro do Destino; usam o singular ou o plural certo, também em inglês.
- **As minhas ordens:** «1 ordem(ns) a vigiar, 0 ultrapassada(s)» passa a ter o plural certo («1 ordem», «3 ordens», «1 ultrapassada»), e a frase com os avisos desligados também passa a estar traduzida em inglês.
- **As minhas ordens:** sem ordens, a tabela vazia (só cabeçalhos) deixa de aparecer; a frase de cima já explica que não há nada a vigiar.
- **Património:** sem registos, o gráfico de evolução ocupava ≈ 250 px vazios; passa a uma frase curta e o resto do ecrã sobe.
- **Ilha:** a 1280 px o campo «Objetivo» ficava sozinho numa linha; passa para o cabeçalho, junto do botão «ANALISAR ILHA».
- **Em alta e Flip:** a coluna «Tendência» dizia «vende em imediata»; passa a «venda imediata» (e «vende em ≈ 5 h» quando demora); a 1500 px a tabela já cabe sem barra horizontal.
- **Em alta, Flip e Painel:** um item caro com poucas vendas (ex.: Mamute T8, 0,7 vendas por dia) aparecia em primeiro com «+15,97 M por dia», uma média de 0,2 unidades por dia. O lucro por dia só existe agora quando a tua parte das vendas chega a uma unidade por dia; esses negócios ocasionais continuam visíveis pelo lucro por unidade e pelo lucro total, com «ocasional» na coluna «Lucro por dia».
- **Painel:** o cartão «Melhor oportunidade» passa a avisar quando o flip leva a carga por zonas onde se perde (por exemplo, de uma cidade real até ao Black Market), como os outros cartões.
- **Flip:** com o Black Market como destino, «Como vendes» mostrava «Ordem de venda» embora a venda ao Black Market seja sempre imediata, e ficava sozinho numa linha; agora esconde-se nessa rota.
- **Foco do dia:** a coluna «Fama» só aparece quando o plano tem criações que dão fama (antes ficava cheia de «—» e espremia as outras colunas).
- **Plano de refino:** a 1280 px o botão «A minha especialização» ficava sozinho numa linha; passa para a última linha, junto de «Incluir Caerleon e Brecilien».
- **Histórico de oportunidades:** com a aplicação fechada, as oportunidades ficavam «abertas» e, ao reabrir, «aberta há …» e a duração típica contavam as horas fechadas. Um episódio sem observação há mais de 1 h (ou 3 intervalos de gravação) só conta até à última vez que foi visto; ao gravar, fecha nessa hora e, se a oportunidade voltar, começa um episódio novo (a pausa deixa de contar como tempo aberto).
- **Tabelas:** em janelas estreitas (1280 px) as colunas encolhiam até cortar títulos e valores (muito visível na Criação); agora mantêm a largura e a tabela desliza na horizontal. Vale para as tabelas de todos os ecrãs com uma coluna elástica.

### Técnico
- `Core/Localization/Plural` (singular ou plural certo), `Controls/BindingProxy` também no Foco do dia, `MarketFlip.MinUnitsPerDay`, `OpportunityEpisodes.IsLive` e `RecordRadarAsync(staleAfter)`.
- Ensaios novos em `tools/ensaios`: `ecra <Nome>`, `flips`, `historia`, `ordens`, `focotres`, `focopainel`, `resumos`.
- Base de dados sem alterações (versão 12); 19 testes novos (929 no total).

## [1.3.0] — 2026-12-20

### Novo
- **Inteligência económica › Mercado:** cada oportunidade mostra há quanto tempo está aberta e quantas vezes apareceu nos últimos 7 dias.
- **Capital:** sem minutos por atividade, a prata por hora tem uma ligação «Indicar tempos» que abre o Lucro por hora.
- **Capital › «Contar diários»:** opção (desligada por defeito, como na Criação) que soma ao criar a prata dos diários de trabalhador que a fama enche. Quando está ligada, as notas do Capital e do Assistente dizem que é preciso ter trabalhadores.
- **Capital › «Evitar Caerleon e Brecilien»:** a mesma opção da Criação (desligada por defeito). Com dados reais, a maior parte das opções de criar passa por Caerleon, Brecilien ou o Black Market (229 de 248); evitando-as, o lucro somado cai para cerca de um quarto. Com a opção desligada, o resumo do Capital diz quantas atividades do plano passam por essas zonas.
- **Cidades de risco à vista:** a Criação avisa quando comprar, criar ou vender passa por Caerleon, Brecilien ou o Black Market (zonas onde se perde a carga; a cidade com bónus de comida e poções fica lá); no Capital e no Assistente, refinar e criar por esses sítios soma 15 de risco e diz porquê.
- **Criação › «Evitar Caerleon e Brecilien»:** opção (desligada por defeito) que não compra nem vende em Caerleon, Brecilien ou no Black Market e cria na melhor cidade com bónus fora delas. A Criação lembra esta opção e «Contar diários» entre sessões.
- **Mercado › Quanto duram as oportunidades:** passa a incluir refinar e criar (o motor interno usa os motores validados desde a 1.2.0).
- **Foco do dia:** as linhas que passam por Caerleon, Brecilien ou o Black Market dizem-no. Coluna «Fama» (fama de criação das unidades) e o total de fama de criação do dia no resumo. O cartão do Foco do dia no Painel também mostra a fama de criação e avisa quando a primeira escolha passa por zonas de risco.
- **Assistente:** responde a «onde ganho fama de criação?» com o motor da Criação: mais fama por dia (limitada às vendas), custo ou lucro por cada 1 000 de fama e o que dá fama e ainda lucro.
- **Fama com Premium:** com Premium o jogo dá +50 % de fama; a Criação, o Foco do dia e o Assistente passam a contá-lo (os diários continuam a encher com a fama base).
- **Assistente › onde investir:** diz quanta mercadoria o plano pede para vender por dia (também no objetivo de lucro por dia) (o mesmo aviso do Capital).
- **Interface:** os cartões de indicadores do Painel, do Capital, do Património, do Plano de investimento, do Foco do dia e da Ilha entram um a um (≤ 240 ms no total; respeita «Animações suaves» e a definição do Windows).
- **Criação › fama:** colunas «Fama» e «Por 1 000 de fama» (lucro ou custo por cada 1 000 de fama de criação, com o +50 % do Premium se o tens) e ordenação «Mais lucro por fama», para subir a especialização ganhando ou gastando o mínimo de prata. Coluna «Fama/dia» e ordenação «Mais fama por dia» (limitada a 30 % das vendas reais) para subir depressa. Ao escolher «Mais fama por dia», «Só com lucro» desliga-se (a fama mais rápida costuma custar prata). O detalhe de cada linha explica a fama (total, custo ou lucro por cada 1 000 e fama por dia). Nas ordenações de fama, o resumo lembra que «Contar diários» soma a prata dos diários que a fama enche.

### Corrigido
- **Interface:** na Criação, as colunas de fama só aparecem nas ordenações de fama, «Lucro/foco» só com «Com foco» e «Diários» só com «Contar diários» (a tabela tinha demasiadas colunas e cortava os títulos); no Capital, as opções «Contar diários» e «Evitar Caerleon e Brecilien» ficam numa linha própria; no Mercado, a idade dos preços e o histórico da oportunidade ficam numa só linha (a terceira linha ficava cortada) e «Fonte: ?» passa a «Fonte: sem registo».
- **Assistente › onde gastar o foco:** usava as opções do Capital (com Caerleon e Brecilien) e podia divergir do Foco do dia; passa a usar o mesmo cálculo, a mesma escolha de cidades e a ilha, como o Foco do dia e o Painel.
- **Foco do dia:** a caixa «Incluir Caerleon e Brecilien» (desligada por defeito) só valia para refinar; a criação ignorava-a e recomendava, por exemplo, comida criada em Caerleon. Passa a valer para as duas, também no cartão do Painel (que usa a mesma escolha, agora guardada nas definições) (dados reais: o lucro do plano de foco passou de ≈ 1,9 M para ≈ 595 mil, sem zonas de risco).
- **Quanto duram as oportunidades:** enquanto nenhuma oportunidade de um tipo acabou, a duração típica aparece como mínimo («≥ 40 min») em vez de «0 min».
- A explicação «Selecionada porque …» do Mercado da Inteligência económica aparecia em português na versão inglesa.

### Técnico
- `tools/ensaios`: programa de ensaios com dados reais (sempre sobre uma cópia da base de dados; recusa a verdadeira), com modos para validar cálculos, comparar ecrãs e tirar imagens.
- `Controls/BindingProxy` (visibilidade de colunas), `Motion.Stagger`, `CraftingResult.Fame`/`PlayerFame`/`FamePerDay`, `CraftingSettings.AvoidRiskyCities`, `OpportunityEpisodes.Track`.
- Definições novas: `CraftingIncludeJournals`, `CraftingAvoidRiskyCities`, `EconomyIncludeJournals`, `EconomyAvoidRiskyCities`, `FocusIncludeRiskyCities` (todas desligadas por defeito).
- Auditoria em `docs/auditoria-1.2.md`; base de dados sem alterações (versão 12).
- 17 testes novos (910 no total).

## [1.2.0] — 2026-12-19

### Novo
- **Inteligência económica › Mercado › Quanto duram as oportunidades:** a aplicação volta a guardar o histórico das oportunidades e mostra, por tipo de operação, quantas apareceram nos últimos 7 dias, quanto duram (mediana), quantas duraram 1 h e 6 h, o lucro médio e como acabaram (ainda rentáveis, pioraram, desapareceram). Só grava quando o motor de mercado já calculou, com o intervalo e os dias das Configurações.
- **Património › Previsto vs realizado:** das vendas com previsão (compras registadas a partir do Mercado ou de Simular ordem), quanto do lucro previsto se realizou, quantas chegaram ao previsto e quantas deram lucro; coluna «Lucro previsto» nas operações concluídas.

### Alterado
- **Preço de venda mais prudente:** nunca passa o preço médio das vendas reais (antes podia ir até 15 % acima). Afeta Em alta, Flip, Refino, Criação, Foco do dia, Ilha e Inteligência económica.
- **Qualidade esperada na Criação:** com ordem de venda, só conta uma qualidade (Bom, Notável…) que se tem vendido nessa cidade.
- **Alertas inteligentes, Plano de investimento, Lucro por hora e Mercado da Inteligência económica** calculam refinar com o Plano de refino (sem foco, 50 unidades) e criar com a tua especialização, a cidade com bónus e os bónus do dia, como os ecrãs Refino e Criação.
- **Item › Centro de Decisão:** refinar e fabricar com os mesmos motores, sem foco.

### Corrigido
- O refino do motor de mercado contava foco que o jogador pode não ter e 100 unidades: os alertas e o Plano de investimento mostravam lucros de milhões em refino.
- A criação do motor de mercado e do Centro de Decisão ignorava a cidade com bónus e os bónus do dia, e ficava por baixo.
- O ranking do Simulador manual do Refino e o Bónus de refino escolhiam sozinhos Caerleon e Brecilien para comprar e vender (o Plano de refino só as usa quando se pedem, porque se pode perder a carga no caminho); uma cidade escolhida à mão continua a contar.
- Texto cortado na coluna «Tendência» do Mercado da Inteligência económica.

### Técnico
- `Services/OpportunityHistoryRecorder`, `OpportunityEpisodes.Summarize`, `ProfitAnalytics.PredictionHits`, `CraftingSettings.ForPlayer` (definições de criação partilhadas), `RankingSettings.IncludeRiskyCities`.
- Validação dos motores de refino e criação com dados reais em `docs/validacao-motores.md`.
- Base de dados sem alterações (versão 12).
- 12 testes novos (893 no total).

## [1.1.0] — 2026-12-15

### Novo
- **Inteligência económica**, área nova do menu (Inteligência), com sete separadores que partilham os mesmos motores:
  - **Assistente:** perguntas em português ou inglês («tenho 5 milhões, onde invisto?», «quero 500 mil por dia», «refinar ou criar?», «onde gasto o foco?», «melhores oportunidades», «o que faço com o meu stock?», «a minha ilha compensa?»), respondidas pelos motores da aplicação com as contas, alternativas, riscos e fontes à vista. Sem IA generativa e sem enviar nada para fora do PC.
  - **Capital:** compara mercado, Black Market, transporte, refinar, criar, encantar, ilha e foco com a mesma régua (lucro líquido por dia) e reparte o capital, os minutos por dia, o foco e o risco aceite. Lucro por dia, semana e mês, ROI a 30 dias, dias até recuperar o capital, prata por hora, risco, qualidade e idade dos dados, o porquê de cada escolha e o que ficou de fora. Separa o que se repete todos os dias das rondas únicas.
  - **Património:** capital inicial, movimentos de prata (entradas, saídas, receitas, despesas, perdas), stock com a cidade onde está guardado, venda total ou parcial, operações concluídas e evolução. Lucro realizado, não realizado (estimado) e previsto sempre separados; o stock vale o preço de venda realista onde está.
  - **Mercado:** oportunidades por prioridade (pontuação de 9 fatores × frescura dos dados), com fonte, idade, risco e fatores; tendências de preço de todos os itens com histórico (possível compra/venda, a subir, a descer, estáveis, voláteis) e «dados insuficientes» quando o histórico não chega.
  - **Cadeia de produção:** para um produto final, compara comprar feito, comprar os refinados e criar, comprar os recursos, refinar e criar, e criar o .0 e encantar, com os passos e o custo de cada passo.
  - **Plano de investimento** e **Lucro por hora** (vindos do Conselheiro, sem mudanças).
- **Item › Simular ordem:** comprar já ou pedido de compra, ordem de venda ou vender já, em quaisquer cidades: preço executável contra o anunciado (cada parte ao seu preço), impostos e taxas, fila à frente, tempo só com vendas reais, e a operação completa.
- **Ligações entre ecrãs:** do Mercado e do Capital para Simular ordem e para a Cadeia de produção; registar compras no Património; pôr as compras de uma estratégia na Lista de compras.

### Alterado
- O Conselheiro saiu da Gestão: os seus separadores estão agora na Inteligência económica.

### Corrigido
- Uma escolha numa lista com o nome «Item» podia fazer a aplicação fechar ao pesquisar outra vez (WPF).

### Técnico
- Base de dados versão 12 (tabela `CashEntries` e coluna `Trades.StorageCity`), com cópia automática antes de migrar; os dados da 1.0.0 mantêm-se.
- Motor económico em `Core/Economy` (registo comum por dia, alocador, inteligência de mercado, cadeia de produção, simulador de ordens, assistente) sobre os motores existentes: refinar e criar vêm sempre do Plano de refino e da Criação.
- 92 testes novos (881 no total).

## [1.0.0] — 2026-12-14

### Novo
- **Ilha** (Produção › Ilha): o que construir, produzir e vender na ilha pessoal para o maior lucro líquido, com os preços reais, o capital, o foco e o tempo do jogador.
  - **ANALISAR ILHA:** melhor combinação para 7 objetivos e estratégias conservadora, equilibrada e agressiva; o que fazer em cada lote, quando recolher, quanto comprar e vender por ciclo, custos únicos e por dia, lucro por semana, mês e ano em ciclos reais, ROI, dias até recuperar o investimento, riscos e previsão de 90 dias.
  - **Atividades:** quinta, horta, ovos e leite, criação no pasto e no canil, casas com trabalhadores de recolha, pontuadas por lucro, liquidez, capital, risco, trabalho e foco; montarias com as três formas de as obter; **cozinha e poções** com os produtos da ilha (cozinhar vs vender em bruto).
  - **Cenários** «e se…» guardados e comparados; **Foco** repartido entre a ilha, refinar e criar.
  - Tier máximo de cultivo e de criação, transporte com rota segura e montaria, opção de vender na melhor cidade.
- **Painel** (ecrã inicial): melhor oportunidade, melhor refino, lucro do Foco do dia, estado do mercado, atividade por minuto, ordens, lista de compras, alertas, capital e a tua ilha, cada um com ligação à ferramenta.
- **Qualidade ao criar:** o equipamento conta com a qualidade esperada (68,9 % Normal, 25 % Bom, 5 % Notável, 1 % Excelente, 0,1 % Obra-prima) e os preços de cada qualidade, na Criação, no Foco do dia e no Painel. Opção «Contar qualidade».
- **Vendas em tempo real:** o histórico hora a hora chega pelo NATS em segundos; nova coluna «Última venda».
- Foco do dia com a opção «Ilha».

### Alterado
- **Redesign completo:** tema carvão e âmbar, ícone e marca novos, menu por áreas (Visão geral, Mercado, Produção, Logística, Gestão, Sistema) recolhível, caminho «onde estou» e contadores no menu.
- Animações curtas, com a opção «Animações suaves» nas Configurações (desligam-se também com a definição do Windows).
- Vendas pedidas à API de 10 em 10 minutos (eram 30) e preços de 3 em 3 minutos em instalações novas (eram 5).
- Em alta e Flip: vendas de 1 h · 6 h · 24 h e a última venda numa só coluna, tendência com o tempo até vender, lucro por dia com o que as ordens permitem agora, botões em ícone; a tabela cabe a 1500×900.
- As minhas ordens, Simulador manual, Plano de investimento, Criação e Centro de Decisão ajustados para não cortarem colunas.

### Corrigido
- Colunas de vendas vazias em muitos itens: passam a mostrar sempre o número registado e avisam quando a API vem atrasada.
- Textos das Configurações que ainda falavam em «builds».
- Diagnóstico: «próxima volta em 90 s ago» em inglês.

## [0.35.0] — 2026-12-13

### Novo
- **Plano de refino:** material a comprar (já com o retorno da estação), cidade de compra, de refino e de venda, foco, montaria, percursos e confiança de 0 a 100.
- **Oportunidades de refino** para todos os produtos refináveis, pedra encantada incluída.
- **Especialização** de refinação e de criação do Quadro do Destino, à mão ou lida de prints (OCR local), usada em todos os cálculos com foco.
- **Bónus de criação** por cidade e bónus diários de criação, aplicados sozinhos na Criação.
- **Diários de trabalhador** na Criação, com opção de os contar no lucro.
- **Foco do dia:** onde o foco rende mais hoje, entre refinar e criar.
- **Lista de compras** por cidade, com custo, peso e montaria, a partir do Plano de refino, da Criação e do Flip.
- Comparação entre criar já encantado e criar o .0 e encantar.
- Flip: quantidade máxima com lucro e preço a que o lucro acaba.
- Escolha do servidor: Europa, Américas ou Ásia, cada um com a sua base de preços.

### Alterado
- As análises em segundo plano só correm quando um ecrã as usa ou há alertas inteligentes ligados.
- Os relógios de cada ecrã param com o ecrã fechado; caches de ícones e traduções mais pequenas.
- As Configurações gravam depois de uma pausa na escrita.
- Criação e Encantar usam preços até 24 h por defeito.
- Menu: a entrada «Produção» (grupo Produção) deu lugar a «Refino» e «Criar e encantar»; entraram também «Foco do dia» e «Lista de compras».

### Corrigido
- «Só com vendas» escondia quase tudo enquanto as vendas ainda estavam a chegar.
- O monitor de mercado deixava de aceitar preços novos ao chegar às 5 000 linhas.
- Avisos de compilação (SQL e nulabilidade).

## [0.34.0] — 2026-12-12

### Novo
- **Em alta** (ecrã inicial): itens que se vendem com lucro, unidades vendidas em 1 h, 6 h e 24 h, tendência, preço a pôr à venda, tempo estimado até vender e lucro por dia.
- **Flip** num só ecrã: qualquer cidade para qualquer cidade, dentro da mesma cidade ou para o Black Market.
- **Bónus de refino:** bónus fixos das cidades e os dois bónus diários do jogo, indicados pelo jogador, que contam em todos os cálculos de refinação.
- Filtros comuns às tabelas de mercado, com seis filtros rápidos.
- Aviso do Albion Data Client ao abrir, com opção para o ignorar.

### Alterado
- **Preço de venda realista** em todas as ferramentas: usa as vendas reais hora a hora de todo o catálogo, limita preços absurdos e não se deixa baixar por uma ou duas unidades soltas.
- Criação, encantamento e refinação mostram, por defeito, só itens com vendas nos últimos 3 dias.
- Plano de investimento: pede a análise e o histórico de que precisa ao abrir. Lucro por hora respeita o capital disponível.
- Favoritos, ordens e alertas só contam preços das últimas 24 horas.
- Um só tema, azul-noite com dourado, sem animações. Menu reorganizado, com uma entrada por assunto.
- Centro de Decisão e avisos: em vez de transportes entre cidades, só Caerleon → Black Market.

### Corrigido
- O painel das contas, na Criação e no Encantar, empurrava a tabela para fora do ecrã.
- Um pedido de «abranda» da API passa a travar todos os pedidos, em vez de alguns falharem.
- Números com vírgula ao lado de outros com espaço nas mesmas tabelas.
- Tradução para inglês que não chegava a todos os textos.
- A página pública ficava sem o `SHA256SUMS.txt` de algumas versões.

### Removido
- Dashboard, Opportunity Radar, Anomalias, Transporte, Arbitragem, Carga mista, Profit Tracker, Economia Pessoal, Intelligence Engine, Item Intelligence, Smart Buying, Builds, Equipamento, Jogadores, Guia da Ilha, Recomendações e Simulador. Os registos existentes continuam na base de dados.

## [0.33.0] — 2026-12-11

### Aplicação — Guia da Ilha
- **Nova entrada no menu** (Economia › Guia da Ilha): o que fazer na ilha pessoal, com os preços reais.
- **Definições:** cidade da ilha (bónus), nível (1 a 6), Premium, especialização de agricultura (0 a 100), foco por dia e mercado onde vendes.
- **Ganhos:** lucro por dia, por semana e por mês, foco usado, capital para começar e quanto custa a ilha até ao nível escolhido.
- **Plano recomendado para os lotes (layout):**
  - cada lote vai para o que rende mais agora;
  - o foco vai para os lotes onde cada ponto rende mais prata;
  - nenhum produto ocupa mais lotes do que o mercado compra (histórico de vendas) e lotes a perder prata ficam vazios.
- **Plantação** (quinta e horta, todas as sementes T1–T8): colheita por lote, custo das sementes que não voltam, lucro por dia com e sem foco, foco gasto, prata por ponto de foco, retorno de sementes e procura.
- **Animais:** ovos e leite (pasto), criação de crias (cavalos, bois, gado) e canil (lobos, javalis, ursos, dragões e os animais das facções). Mostra o tempo até crescer, a comida e o seu custo (escolhe a mais barata; a preferida alimenta o dobro), a hipótese de cria com e sem foco e o capital.
- **Montarias:** todas as que se fazem com animais da quinta, com a receita, o animal mais barato (comprado ou criado na ilha), os materiais e o lucro.
- **Níveis e upgrades:** lotes por nível (1 a 16, mais 2 pequenos), preço normal e com o desconto da primeira vez, e em quantos dias o upgrade se paga.
- **Guia:** vantagens e desvantagens de cada escolha, produção de equipamento na ilha (retorno de recursos com e sem o bónus da cidade) e dicas de layout e de foco.
- **Dados do jogo, não inventados:** tempos, colheitas, retorno de sementes e crias, foco, nutrição, bónus das cidades, níveis da ilha e receitas das montarias vêm dos ficheiros oficiais do jogo (ao-bin-dumps), confirmados com a wiki. Gerados pela nova ferramenta `tools/generate_farming.ps1` para `farming.json`.
- **Uma suposição, assinalada:** com Premium a colheita duplica (está na wiki); o guia aplica o mesmo aos ovos e ao leite.
- 8 testes novos.

## [0.32.0] — 2026-12-11

### Aplicação — Flip Caerleon → Black Market
- **Nova entrada no menu** (Economia › Flip Black Market): o que comprar em Caerleon para vender logo ao Black Market, sem viagem.
- **Dois modos de compra, lado a lado:**
  - **compra direta**, às ordens de venda de Caerleon;
  - **pedido de compra** em Caerleon, ao preço do melhor pedido atual mais a taxa de 2,5 %: mais barato, mas demora. Mostra quanto tempo deve levar a encher, ao ritmo das vendas da cidade. Só conta quando o melhor pedido está, no máximo, 30 % abaixo da venda mais barata em Caerleon: pedidos muito abaixo do mercado quase nunca enchem e davam lucros irreais.
- **Por flip:** lucro por unidade de cada modo, o melhor modo, quantidade (pelas ordens conhecidas), investimento, lucro líquido (já sem o imposto do Black Market) e ROI.
- **Velocidade de venda:** quantas unidades o Black Market comprou por dia, a facilidade de venda e o lucro por dia a esse ritmo.
- **Cada preço com a sua idade:** Caerleon e Black Market em separado, a verde até 15 minutos, âmbar até 45 e vermelho depois disso. Por defeito só entram preços com menos de 3 horas (os preços do Albion Data Project têm muitas vezes 1 a 4 horas).
- **Qualidade melhor mais barata:** o Black Market aceita qualidade igual ou superior à da ordem, por isso compara também comprar uma qualidade melhor quando sai mais barata.
- **Atualização constante:**
  - recalcula sozinho sempre que chegam preços novos de Caerleon ou do Black Market;
  - confirma na API os 40 primeiros de 2 em 2 minutos e vai buscar o histórico de vendas que falte;
  - mostra se o feed em tempo real está ligado e há quantos segundos foi atualizado.
- Se a mesma compra serve várias ordens do Black Market (de qualidades diferentes), aparece uma só vez, com a que paga mais.
- **Filtros e ações:** filtros, 5 ordenações, preços suspeitos («NÃO COMPRAR»), confiança, «Comprei», «Ver item» e favoritos.

### Aplicação — preços mais precisos
- **Quantidades do feed em tempo real:** quando a melhor ordem se mantinha mas apareciam outras (ou uma era vendida em parte), a quantidade disponível ficava presa à primeira vista. Agora atualiza-se. Afeta o transporte, o flip, o Black Market e tudo o que usa quantidades.
- **Preços do topo das tabelas confirmados na API de 5 em 5 minutos** (eram 10), em Transporte, Flip na cidade, Criação, Encantar e Em alta.

### Repositório (GitHub)
- `atp espelhar` já não pára no PowerShell 5.1 do Windows quando a versão ainda não está na página pública.

## [0.31.0] — 2026-12-11

### Aplicação — vendas por cidade e melhor cidade para vender
- **Novo cartão «Vendas por cidade»** em Preços e histórico (o ecrã que abre qualquer item, incluindo pela pesquisa Ctrl+K). Para cada cidade e para o Black Market mostra:
  - unidades vendidas na **última hora, 6 h, 24 h, 7 dias e 30 dias**, e a média por dia;
  - preço médio das vendas das últimas 24 h;
  - preço a que se vende lá e de onde vem: ordem de venda atual, venda imediata ao Black Market, ou a média das vendas quando o preço atual é antigo;
  - prata que fica por unidade depois das taxas (com ou sem Premium, conforme as Configurações), quanto vale o mercado por dia e quando foi a última venda.
- **Melhor cidade para vender**, em destaque e com a explicação:
  - escolhe a cidade que paga mais por unidade, mas só entre as que vendem bem (pelo menos 1 por dia e pelo menos 20 % do que se vende na cidade com mais vendas);
  - assim, uma cidade com preço alto onde quase nada se vende não é recomendada;
  - diz também onde se vende mais, se for outra cidade.
- **Origem dos números:** as unidades vêm do histórico do Albion Online Data Project, por hora (1/6/24 h) e por dia (7/30 dias), na qualidade escolhida. Sem histórico, as colunas mostram «—» e o cartão diz o que faltou; nada é inventado.
- **Pedidos à API:** o histórico horário de todas as cidades vem num só pedido e fica guardado 15 minutos.
- Textos traduzidos para inglês e 7 testes novos.

### Aplicação — Economia Pessoal, fase 3: ecrã «Economia Pessoal»
- **Nova entrada no menu** (Inteligência › Economia Pessoal) com 7 indicadores:
  - total de vendas, total de compras e lucro comercial;
  - perdas PvP (custo real e estimado à parte);
  - lucro líquido, marcado como ESTIMATIVA quando inclui perdas avaliadas ao mercado;
  - prata ganha por dia e prata perdida por dia.
- **Filtros:** hoje, últimos 7 dias, últimos 30 dias, este mês e histórico completo.
- **Gráfico diário:** lucro comercial a verde e perdas PvP a vermelho.
- **Histórico de transações** (compras e vendas registadas, com o lucro de cada venda) e **histórico de mortes** (com o valor perdido e a origem do valor).
- Compras e vendas vêm do Profit Tracker, com os mesmos cálculos; as perdas vêm das mortes do killboard (fases 1 e 2). Nada é inventado: sem registos, os valores ficam a zero e o ecrã explica porquê.

### Aplicação — Economia Pessoal, fase 2: valor das perdas
- **Cada morte mostra o valor do que levavas,** item a item e no total, com a origem de cada valor:
  - **custo real**, quando registaste a compra desse item e qualidade no Profit Tracker;
  - **mercado atual**, a venda mais barata recente nas cidades (dentro da idade máxima das Configurações), com a cidade e a idade;
  - **preço antigo**, o último preço conhecido, assinalado a âmbar;
  - **sem dados**, para itens não comerciáveis ou sem preço; contam 0.
- O total separa sempre o custo real das estimativas. O Black Market e preços com datas impossíveis não contam; reparações e a parte destruída não são estimadas.
- Nova coluna «Valor (est.)» na lista de mortes.

### Aplicação — Economia Pessoal, fase 1: mortes pelo killboard
- **Novo separador «Mortes (killboard)»** no Profit Tracker.
  - Associa o teu personagem pelo nome. O nome só vai para a API oficial do Albion.
  - A partir daí, a aplicação lê as tuas mortes no killboard oficial de 5 em 5 minutos (só a API pública; nada toca no jogo).
- **Cada morte** mostra a hora, quem te matou, a zona, o IP e os itens que levavas (equipados e no inventário, com quantidade e qualidade).
  - Mostra-se o que levavas, não o que foi destruído ou apanhado por outros: o killboard não o diz.
- **Avisos:**
  - aviso no ecrã sem tirar o foco ao jogo e, opcionalmente, no Discord;
  - só das mortes depois de associares o personagem (as antigas ficam no histórico).
- **Sem duplicados:** cada morte guarda-se uma vez (EventId único).
- O killboard publica as mortes com alguns minutos de atraso e só mostra as 10 mais recentes.
- **Base de dados v11:** uma tabela nova (`DeathEvents`), com cópia de segurança automática antes da migração. Os dados existentes não mudam.

### Aplicação — redesign premium, fase 3: Dashboard e Centro de Decisão
- **Best Next Move em destaque:**
  - fundo com um toque da cor de destaque e etiqueta com ícone;
  - ícone do item emoldurado e título maior;
  - painel de métricas com o lucro líquido em grande, mais investimento, ROI, confiança, pontuação, risco e qualidade dos dados;
  - explicação «porquê» num bloco próprio.
- **Cartões KPI** com ícone, rótulo e detalhe discreto (capital, lucro realizado e potencial, capital investido, oportunidades, margem, capital necessário, favoritos).
- O estado do mercado aparece numa pastilha por baixo do título; as ligações sublinham-se ao passar o rato.
- **Centro de Decisão:**
  - cada alternativa tem uma faixa à esquerda com a cor do risco;
  - a melhor opção tem fundo e faixa de destaque;
  - ícones das operações num quadrado suave;
  - o veredicto tem barra lateral com a cor do resultado;
  - cabeçalho do item maior e favoritos/recentes alinhados à esquerda.
- Correção: textos repetidos («Risco risco muito baixo», «Dados dados bons») no Dashboard e nos alertas inteligentes.

### Aplicação — redesign premium (fases 1 e 2 de 6)
- **Novo design system** com paleta *Dark Premium* (fundos #0B0D12–#202A39, bordas #252D3B/#1D2531/#344154 e texto #F1F5F9/#A0AEC0/#697586) e **uma cor de destaque azul-violeta** em vez do dourado.
- **Cores funcionais:** verde (lucro), vermelho (prejuízo), âmbar (atenção), **azul (informação)** e roxo (especial).
- **Temas:** Dark Premium, **Midnight** (substitui o AMOLED) e **Light Professional**. A escolha guardada continua válida.
- **Tipografia e espaçamentos:** escala tipográfica (26/18/15/13/11,5), raios 6/8/10, espaçamento em múltiplos de 4.
- **Controlos redesenhados:** botões (principal, secundário e os novos fantasma e de perigo), campos, listas, interruptores, tabelas mais densas com o cabeçalho no tom do cartão, dicas e barras de progresso.
- **Componentes globais reutilizáveis:** cartão, títulos, rótulos, legendas, pastilhas de estado, estados vazios.
- **Barra lateral:** logótipo, nome completo e versão; a barra da página ativa cresce com uma animação curta.
- **Barra de cima:** título da página em destaque, pesquisa Ctrl+K mais larga, e atalhos para Alertas e Configurações.
- Correção: o cursor dos campos de texto era sempre branco e desaparecia no tema claro.
- Verificação visual na app real: Dashboard, Radar, Transporte, Produção, Smart Buying, Centro de Decisão e Configurações, nos três temas.
  - Corrigido: o nome da app sobrepunha-se ao botão do menu (barra lateral 12 px mais larga).
  - Corrigido: a legenda do gráfico do Smart Buying ainda falava em «dourado».
- Auditoria, inventário de funcionalidades e plano do redesign em `docs/redesign/01-auditoria-e-plano.md`.

### Repositório (GitHub)
- Investigação técnica do *Automatic Economy Tracker* em `docs/investigacao/automatic-economy-tracker.md`. Cobre ficheiros locais do Albion, a API do killboard testada ao vivo, a avaliação das perdas com os preços da app, as ferramentas existentes, a arquitetura e o plano por fases. Não houve alterações à app.
- **O código-fonte passou a ser privado.** A página pública mostra agora só o necessário para quem usa a app: os instaladores (Releases), as notas de cada versão, este changelog e o README. As atualizações automáticas das apps já instaladas continuam a funcionar, porque os Releases 0.29.0, 0.29.1 e 0.30.0 foram copiados para a página pública.
- **Botão «downloads» real:** conta apenas os downloads do instalador e da versão portátil em todos os Releases, sem as verificações automáticas de atualização da aplicação. É recalculado a cada 6 horas e sempre que sai uma versão nova.
- README reescrito com um tom mais profissional, com visão geral e princípios do projeto, tabelas de funcionalidades, ficheiros e requisitos do sistema, uma secção de segurança e privacidade, a estrutura do código e como pedir suporte.

## [0.30.0] — 2026-12-06

### Aplicação
- **Idioma da interface: português ou inglês.** Nova opção em *Configurações › Aparência › Idioma / Language*. A troca aplica-se ao reiniciar, com o botão «Reiniciar agora».
- **Nomes oficiais dos itens em inglês** quando a interface está em inglês (9 799 itens, os mesmos nomes do jogo).
- Cerca de 2 600 textos traduzidos: menus, ecrãs, tabelas, avisos, explicações das oportunidades e caixas de mensagem.
- **A tradução é feita só no que se vê.** Os cálculos, filtros e dados guardados não mudam com a língua.
- **Primeira instalação:** segue a língua do Windows (português, se o Windows estiver em português; inglês nos outros casos). Quem já usava a aplicação continua em português até escolher outra língua.
- Textos que ainda não tenham tradução aparecem em português e ficam listados em `logs\idioma-em-falta-en.txt`, para os completar nas próximas versões.
- Opção de arranque `--lang=en` / `--lang=pt` para usar uma língua só nessa sessão.

### Repositório (GitHub)
- README novo, para quem descarrega: funcionalidades, capturas de ecrã, instalação, segurança e perguntas frequentes, com um resumo em inglês.
- Instalador v0.29.1 analisado no [VirusTotal](https://www.virustotal.com/gui/file/d550f18b526d05cc856dac85d1bf9fa566ffa11a04e0b9bac9cebc1dea1bfde5): 64 de 65 antivírus sem deteção. O único aviso é heurístico (Trapmine).
- Descrição, site e 20 tópicos do repositório; notas do Release reescritas; relatórios técnicos movidos para `docs/desenvolvimento/`.
- Este `CHANGELOG.md`.
- Ferramentas `tools/i18n/` para extrair os textos da interface e medir a cobertura da tradução.

## [0.29.1] — 2026-12-06
- Guia de automação, instalação e atualizações (`docs/automacao-e-atualizacoes.md`).
- Instruções de instalação pelo `Setup.exe` no README.
- Primeira atualização automática real: 0.29.0 → 0.29.1 (pacote delta de 0,2 MB), com os dados preservados.

## [0.29.0] — 2026-12-06
- **Instalador** (`Setup.exe`, Velopack) com atalhos e desinstalação pelo Windows; versão portátil em `.zip`.
- **Atualização automática:** procura a versão estável ao abrir, descarrega e valida (SHA-256), e reinicia sem perder dados. Tem proteção contra reinícios em ciclo e uma secção *Configurações › Atualizações*.
- Cópia de segurança automática da base de dados antes de cada alteração ao seu formato.
- Versão única em `Directory.Build.props` (aplicação, instalador, tag e Release).
- GitHub Actions: CI (compila e testa a cada envio) e Release (publica o instalador a partir de uma tag aprovada).
- Sincronização PC → GitHub com validação antes de enviar e proteção contra ficheiros sensíveis.
- Correção: o OCR da Destiny Board podia confundir nomes curtos (ex.: «Espa&» lido como «Besta»).

## [0.28.0] — 2026-12-06
- **Desempenho:** preço de um item ~1000× mais rápido, com um índice por item.
- Leitura dos preços no arranque 33 % mais rápida.
- Arranque rápido da base de dados quando já está atualizada.
- Gravações SQLite 30 % mais rápidas.
- Pedidos repetidos ao mesmo item partilhados; pausa de 30 s depois de uma falha da API.
- Arranque fora da thread da interface.
- Um erro repetido já não abre janelas atrás de janelas.
- Tempos de arranque e de navegação no registo; programa de benchmarks.

## [0.26.0]
- **Smart Buying:** comparador de equipamento por preço real × Item Power. Mostra o custo por IP, a análise incremental («compensa subir?»), recomendações explicadas e o *Cost of Replacement*. Liga-se ao Build Optimizer.
- **Destiny Board Scanner:** lê os níveis das especializações a partir de capturas, com OCR local do Windows e revisão obrigatória.
- Perfis de especializações (criar, duplicar, exportar/importar, histórico de importações); IP real por peça; comparação de builds 2.0.

## [0.25.0]
- **Intelligence Engine:** pontuação 0–100 por oportunidade com 9 fatores configuráveis e explicação do porquê.
- Qualidade dos dados, *Market Risk Analyzer* (5 classes) e *Market Forecast* (24 h / 3 / 7 dias).
- *Black Market Intelligence*, histórico de oportunidades, *Item Intelligence* e plano de investimento.
- Profit Tracker 2.0, lucro por hora 2.0 e alertas inteligentes 2.0 (com Discord).

## [0.24.0]
- **Opportunity Radar:** todas as oportunidades numa só tabela, mais as anomalias de mercado.
- Conselheiro, simulador de investimento e lucro por hora.
- Profit Tracker com lucro realizado e gráficos.
- Histórico 2.0, liquidez em 6 classes, ações rápidas na pesquisa (Ctrl+K) e alertas inteligentes.

## [0.23.0]
- Interface redesenhada: 16 entradas em 5 categorias, pesquisa global Ctrl+K e 3 temas.
- Dashboard «onde ganhar prata agora», Centro de Decisão Económica e Portfólio.

## [0.22.0]
- Confiança 0–100 em todas as oportunidades.
- Comparar tiers, encantamentos e qualidades pelo IP e pelo preço.
- «Fabricar ou comprar feito», alertas de preço e exportar tabelas para CSV.
- Histórico 24 h / 7 / 30 / 90 dias.

## [0.21.0]
- **Encantar:** compensa subir com runas, almas ou relíquias? Procura onde os materiais estão mais baratos.

## [0.20.0]
- Caerleon → Black Market sem viagem, flip na mesma cidade e «As minhas ordens» (avisa quando alguém te passa à frente).

## [0.19.0]
- Lucros mais certos: cada parte dos ingredientes ao preço da sua ordem e deteção de preços falsos («⛔ NÃO COMPRAR»).
- Registo de trocas, carga mista, criação de equipamento (9 966 receitas reais) e cópias de segurança diárias.

## [0.10.0 – 0.16.0]
- Atualização automática de todo o mercado e ícones reais dos itens.
- Temas, animações e deteção de preços suspeitos.
- **Albion Intelligence:** Build Optimizer (máximo IP pelo mínimo de prata), Best Builds a partir do killboard oficial, Player Intel, Transport GPS e Roads of Avalon.

## Versões iniciais
- Mercado europeu em tempo real (API + feed NATS) e catálogo de 9 799 itens em português.
- Refinação com as receitas oficiais do jogo, transporte para Caerleon e Black Market, tendências, Dashboard, favoritos, histórico e configurações.
