# Análise de Preços de Hardware (Hardware Price Analysis)

A ideia desse projeto é responder à pergunta principal: **ficou mais caro para o brasileiro adquirir computadores adequados a diferentes perfis de uso?** Para responder a essa pergunta, vou considerar a evolução dos requisitos recomendados de hardware dos softwares mais populares para cada perfil de uso, os preços dos componentes, a inflação e o poder de compra da população.


## Perfis de uso analisados

* **Básico:** navegação, estudos, pacote Office e consumo de mídia.
* **Intermediário:** edição de imagens, jogos de média exigência gráfica e multitarefa.
* **Avançado:** jogos com alta exigência gráfica, edição de vídeos, modelagem 3D e renderização.


## Metodologia proposta

Para cada perfil analisado, escolherei de 3 a 5 softwares populares em cada ano e utilizarei seus requisitos recomendados para definir uma configuração adequada. A análise será realizada, a princípio, em anos alternados, e o ano inicial dependerá da disponibilidade dos dados históricos de preços.


## Dados utilizados

* **Preços de hardware:** API de dados do [SetupBarato](https://setupbarato.com.br), com preços semanais de placas de vídeo, processadores e memórias RAM, desde junho de 2026. Para os anos anteriores, a fonte ainda está em definição.
* **Requisitos de software:** para identificar a evolução das necessidades de hardware de cada perfil de uso.
* **IPCA (inflação geral):** para comparar preços de anos diferentes considerando a perda de valor do real.
* **Salário mínimo:** para calcular quantos salários são necessários para comprar um componente ou um computador.
* **Rendimento médio da população ocupada:** para dar uma visão mais abrangente do poder de compra.
* **IPCA de computadores pessoais:** para comparar a evolução dos preços dos computadores com a inflação geral.


## Status do Projeto

- [ ] **Fase 1: Coleta de dados** - Em andamento.
  - [x] IPCA geral
  - [x] Salário mínimo
  - [ ] Rendimento médio
  - [ ] IPCA de computadores pessoais
  - [ ] Requisitos de software
  - [ ] Histórico de preços de hardware
    - [x] SetupBarato
    - [ ] Fontes com histórico anterior a junho de 2026
- [ ] **Fase 2: Tratamento e análise exploratória (EDA)**
- [ ] **Fase 3: Definição das configurações de hardware**
- [ ] **Fase 4: Análise de preços e poder de compra**
- [ ] **Fase 5: Visualização dos resultados e conclusões**


## O que já foi feito

* **IPCA:** coleta, tratamento e validação da série mensal pela API do Banco Central, de janeiro de 2015 a novembro de 2026.
* **Índice de preços:** construção de um índice acumulado (janeiro de 2015 = 100) para corrigir valores de datas diferentes.
* **Salário mínimo:** coleta, tratamento e validação da série mensal pela API do Banco Central, utilizando o mesmo período do IPCA.
* **Preços de hardware (SetupBarato):** coleta, via API, do histórico semanal de processadores, placas de vídeo e memórias RAM, e checagens de valores ausentes e duplicados.
* **Segurança:** gerenciamento de credenciais por meio de variáveis de ambiente e configuração do `.gitignore` para proteger credenciais e dados de distribuição restrita.

## Próximos passos

* Realizar o tratamento e a padronização dos dados do SetupBarato.
* Integrar os dados de IPCA e salário mínimo para analisar a evolução do salário mínimo real.
* Coletar dados de rendimento médio e IPCA de computadores pessoais.
* Buscar o histórico de preços de hardware anterior a junho de 2026.
* Escolher os softwares de cada perfil e levantar seus requisitos de hardware.

## Fonte e uso dos dados

Os preços de hardware (desde Junho de 2026) vêm da API do [SetupBarato](https://setupbarato.com.br), usada exclusivamente para fins de estudo e sem fins comerciais. Em respeito às [condições de uso da API](https://setupbarato.com.br/dados), os datasets coletados não são distribuídos neste repositório. O código e a metodologia são disponibilizados para fins de reprodutibilidade, mediante obtenção de uma chave de acesso própria.