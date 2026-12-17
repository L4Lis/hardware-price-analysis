# Análise de Preços de Hardware (Hardware Price Analysis)

A ideia desse projeto é responder à pergunta principal: **ficou mais caro para o brasileiro adquirir computadores adequados a diferentes perfis de uso?** Para responder a essa pergunta, vou considerar a evolução dos requisitos recomendados de hardware dos softwares mais populares para cada perfil de uso, os preços dos componentes, a inflação e o poder de compra da população.


## Perfis de uso analisados

* **Básico:** navegação, estudos, pacote Office e consumo de mídia.
* **Intermediário:** edição de imagens, jogos de média exigência gráfica e multitarefa.
* **Avançado:** jogos com alta exigência gráfica, edição de vídeos, modelagem 3D e renderização.


## Metodologia proposta

Para cada perfil analisado, escolherei de 3 a 5 softwares populares em cada ano e utilizarei seus requisitos recomendados para definir uma configuração adequada. A análise será realizada, a princípio, em anos alternados, e o ano inicial dependerá da disponibilidade dos dados históricos de preços.


## Dados utilizados

* **Preços de hardware:** fontes e período ainda em definição.
* **Requisitos de software:** para identificar a evolução das necessidades de hardware de cada perfil de uso.
* **IPCA (inflação geral):** para comparar preços de anos diferentes considerando a perda de valor do real.
* **Salário mínimo:** para calcular quantos salários são necessários para comprar um componente ou um computador.
* **Rendimento médio da população ocupada:** para dar uma visão mais abrangente do poder de compra.
* **IPCA de computadores pessoais:** para comparar a evolução dos preços dos computadores com a inflação geral.


## Status do Projeto
- [ ] **Fase 1: Coleta de dados** - Em andamento.
- [ ] **Fase 2: Tratamento e análise exploratória (EDA)** - A ser realizada.
- [ ] **Fase 3: Definição das configurações de hardware** - A ser realizada.
- [ ] **Fase 4: Análise de preços e poder de compra** - A ser realizada.
- [ ] **Fase 5: Visualização dos resultados e conclusões** - A ser realizada.


## O que já foi feito

* **IPCA:** coletei a série mensal pela API do Banco Central, de janeiro de 2015 a novembro de 2026.
* **Índice de preços:** montei um índice acumulado (janeiro de 2015 = 100) para corrigir valores de datas diferentes.


## Próximos passos

* Coletar salário mínimo, rendimento médio e IPCA de computadores pessoais.
* Conseguir o histórico de preços de hardware.
* Escolher os softwares de cada perfil e levantar os requisitos.
