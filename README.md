<div align="center">

<img src="docs/imagens/logo.png" width="104" alt="Albion Trade & Refine Pro" />

# Albion Trade & Refine Pro

Ferramenta de análise de mercado para **Albion Online** (servidor Europa).<br>
Identifica as operações mais rentáveis — transporte, Black Market, refinação, criação, flip e encantamento — com preços reais e lucro líquido calculado.

[![Última versão](https://img.shields.io/github/v/release/ricardodzn/Albion-Trade-Refine-Pro?label=vers%C3%A3o&color=c9a45c)](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest)
[![Downloads dos instaladores](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fricardodzn%2FAlbion-Trade-Refine-Pro%2Fmain%2Fbadges%2Fdownloads.json&cacheSeconds=3600)](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-relat%C3%B3rio-394EFF?logo=virustotal&logoColor=white)](#segurança-e-privacidade)
![Plataforma](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Idiomas](https://img.shields.io/badge/idiomas-PT%20%7C%20EN-555)

**[Transferir a versão mais recente](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest)** · [Funcionalidades](#funcionalidades) · [Instalação](#instalação) · [Segurança](#segurança-e-privacidade) · [Changelog](CHANGELOG.md) · [English](#english)

<img src="docs/imagens/dashboard.png" width="900" alt="Dashboard do Albion Trade & Refine Pro" />

</div>

## Visão geral

O Albion Trade & Refine Pro cruza os preços de todos os mercados do servidor Europa e calcula, para cada operação possível, o **lucro líquido real**: impostos, taxas de ordem, taxa da estação, taxa de retorno de recursos e foco incluídos.

Princípios do projeto:

- **Dados reais.** Os preços vêm do [Albion Online Data Project](https://www.albion-online-data.com/) (API e feed em tempo real). Cada valor indica a cidade, a hora e a origem. Os preços antigos ficam assinalados e os que faltam aparecem como «sem dados», nunca estimados.
- **Proteção contra preços falsos.** As ordens isca e os preços implausíveis são detetados e marcados como **NÃO COMPRAR**.
- **Decisões explicadas.** Cada recomendação mostra a pontuação, o risco, a qualidade dos dados e o motivo da escolha.

## Funcionalidades

| Módulo | Descrição |
|---|---|
| **Opportunity Radar** | Todas as oportunidades numa única tabela: transporte entre cidades, Black Market, refinação, criação, flip e encantamento. Filtros por lucro, ROI, investimento, liquidez, tier, encantamento e cidade. |
| **Best Next Move** | A melhor operação do momento, com pontuação de 0 a 100, classe de risco, qualidade dos dados e justificação. |
| **Transporte e Black Market** | Rotas para Caerleon e Black Market com a quantidade disponível, o peso, a capacidade da montada, os custos de viagem e a carga mista otimizada. |
| **Refinação, criação e encantamento** | Receitas oficiais do jogo, com e sem foco, taxa de retorno por cidade, taxa da estação e comparação entre fabricar e comprar feito. |
| **Preços, histórico e previsão** | Comparador entre cidades, gráficos, liquidez, volatilidade e previsão a 24 h, 3 e 7 dias com base no histórico real. |
| **Builds e Item Power** | Build Optimizer (máximo de IP ao menor custo), Smart Buying (custo por IP) e leitura da Destiny Board por OCR local. |
| **Profit Tracker** | Registo de compras e vendas, lucro realizado, ROI e capital investido, com gráficos. |
| **Alertas** | Alertas de preço, ROI, arbitragem, refinação e anomalias, no ecrã e, opcionalmente, no Discord. |
| **Idiomas** | Interface em português e inglês (*Configurações › Aparência*). Em inglês, os itens usam os nomes oficiais do jogo. |

<details>
<summary><b>Capturas de ecrã</b></summary>
<br>

**Opportunity Radar**
<img src="docs/imagens/opportunity-radar.png" alt="Opportunity Radar" />

**Refinação**
<img src="docs/imagens/refinacao.png" alt="Refinação" />

**Transporte para Caerleon e Black Market**
<img src="docs/imagens/transporte.png" alt="Transporte" />

</details>

## Instalação

1. Transferir **`AlbionTradeRefinePro-win-Setup.exe`** a partir da [versão mais recente](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest).
2. Executar o instalador. A instalação é feita por utilizador, sem privilégios de administrador, e cria atalhos no Ambiente de Trabalho e no menu Iniciar.
3. As versões seguintes são instaladas **automaticamente**, com os dados preservados.

| Ficheiro | Utilização |
|---|---|
| `AlbionTradeRefinePro-win-Setup.exe` | Instalador recomendado, com atualizações automáticas |
| `AlbionTradeRefinePro-win-Portable.zip` | Versão portátil, sem instalação |
| `SHA256SUMS.txt` | Somas de verificação SHA-256 de todos os ficheiros |

O botão **downloads** no topo conta os downloads do instalador e da versão portátil em todos os Releases, atualizado de 6 em 6 horas. As verificações automáticas de atualização da aplicação não entram nessa contagem.

> **Aviso do Windows SmartScreen:** o instalador ainda não tem assinatura digital comercial, pelo que o Windows pode mostrar um aviso nas primeiras transferências. Para continuar, escolher **Mais informações › Executar mesmo assim**. A integridade do ficheiro pode ser confirmada pelo SHA-256 e pelo VirusTotal (ver abaixo).

### Requisitos do sistema

| | |
|---|---|
| Sistema operativo | Windows 10 ou Windows 11 (64 bits) |
| Espaço em disco | cerca de 350 MB para a aplicação, mais os dados locais (preços, ícones e cópias de segurança), que crescem com a utilização |
| Ligação à Internet | necessária para os preços de mercado |
| .NET | não é necessário instalar (incluído na aplicação) |

**Recomendado:** o [Albion Data Client](https://www.albion-online-data.com/), que envia em segundos os mercados que abre no jogo.

## Segurança e privacidade

- **VirusTotal:** o [relatório do instalador v0.29.1](https://www.virustotal.com/gui/file/d550f18b526d05cc856dac85d1bf9fa566ffa11a04e0b9bac9cebc1dea1bfde5) indica **64 de 65 motores sem deteção**, incluindo Microsoft Defender, Kaspersky, BitDefender, ESET, Avast e Malwarebytes. O único alerta é heurístico (Trapmine, «Suspicious.low.ml.score»): uma classificação por aprendizagem automática comum em executáveis recentes sem assinatura, e não a identificação de malware.
- **Verificação de integridade:** cada versão publica o ficheiro `SHA256SUMS.txt`. Para confirmar no PowerShell:
  ```powershell
  Get-FileHash .\AlbionTradeRefinePro-win-Setup.exe
  ```
- **Compilação verificada:** cada versão é compilada automaticamente, só é publicada depois de passar todos os testes e inclui as somas SHA-256 de todos os ficheiros.
- **Sem interferência com o jogo:** a aplicação não lê memória, não injeta código e não interceta tráfego de rede. Usa apenas dados públicos.
- **Dados locais:** toda a informação fica em `%LocalAppData%\AlbionTradePro`. Não há contas nem telemetria. As únicas ligações externas são às fontes de preços, às APIs oficiais de ícones e killboard, ao GitHub (atualizações) e ao Discord, este último apenas se os alertas estiverem ativos.

## Perguntas frequentes

**A utilização é permitida pelo Albion Online?**
A aplicação não automatiza ações nem interage com o cliente do jogo; limita-se a analisar preços públicos de mercado.

**Qual é a precisão dos preços?**
Os preços são enviados pelos jogadores que usam o Albion Data Client. Itens pouco negociados podem estar desatualizados; a aplicação indica sempre a idade de cada preço e não preenche lacunas com estimativas.

**São suportados os servidores Americas e Asia?**
Nesta versão, apenas o servidor Europa.

**O código-fonte está disponível?**
Não. Este repositório distribui apenas os instaladores, as notas de cada versão e o [changelog](CHANGELOG.md).

**Como desinstalar?**
Em *Definições do Windows › Aplicações*, como qualquer outro programa.

## Suporte

Erros e sugestões podem ser comunicados em [Issues](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/issues). Indique a versão da aplicação (visível no canto inferior esquerdo) e, se possível, o registo em `%LocalAppData%\AlbionTradePro\logs`.

## English

**Albion Trade & Refine Pro** is a free Windows application for **Albion Online** (Europe server) that identifies the most profitable trades — city-to-city transport, Black Market, refining, crafting, flipping and enchanting — using real market data from the Albion Online Data Project, with taxes, fees and return rates included. It also provides an Item Power build optimizer, price history and forecasts, a profit tracker and alerts. The interface is available in **English and Portuguese** (Settings › Appearance › Language), with official English item names.

[Download the latest release](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest) · [Changelog](CHANGELOG.md) · [Report an issue](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/issues)

---

<sub>Projeto independente, sem qualquer ligação à Sandbox Interactive GmbH. Albion Online é uma marca da Sandbox Interactive GmbH.</sub>
