# Changelog

Todas as alterações à aplicação e ao repositório, da mais recente para a mais antiga.
Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) · versões [SemVer](https://semver.org/lang/pt-BR/).

## [Por lançar]

### Repositório (GitHub)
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
