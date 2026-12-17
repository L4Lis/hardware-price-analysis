# Análise de Preço de Hardware (Hardware Price Analysis)

A ideia desse projeto é responder à pergunta principal: **ficou mais caro para o brasileiro adquirir computadores adequados a diferentes perfis de uso?** Para responder à essa pergunta, vou considerar a evolução dos requisitos recomendados de hardware dos softwares mais populares para cada uso, a inflação e o poder de compra da população.


## Perfis de uso analisados

* **Básico:** navegação, estudos, pacote Office e consumo de mídia.
* **Intermediário:** edição de imagens, jogos populares com gráficos médios e multitarefa.
* **Avançado:** jogos com alta exigência gráfica, edição de vídeos, modelagem 3D e renderização.


## Como pretendo fazer

Para cada perfil analisado, escolherei de 3 a 5 softwares populares em cada ano e usar os requisitos recomendados deles para definir o computador. A análise <ins>provavelmente</ins> será feita em anos alternados, e o ano inicial depende dos dados de preços que eu encontrar.


## Dados utilizados

* **Preços de hardware:** fontes e período ainda em definição.
* **IPCA (inflação geral):** para comparar preços de anos diferentes considerando a perda de valor do real.
* **Salário mínimo:** para calcular quantos salários são necessários para comprar um componente ou um computador.
* **Rendimento médio da população ocupada:** para dar uma visão mais abrangente do poder de compra.
* **IPCA de computadores pessoais:** para ver se os computadores encareceram mais ou menos que os demais produtos.


## Status do Projeto
- [ ] **Fase 1: Coleta de dados** - Em andamento.
- [ ] **Fase 2: Tratamento e EDA** - A ser realizada.
- [ ] **Fase 3: Comparação com o poder de compra** - A ser realizada.


## O que já foi feito

* **IPCA:** coletei a série mensal pela API do Banco Central, de janeiro de 2015 a novembro de 2026.
* **Índice de preços:** montei um índice acumulado (janeiro de 2015 = 100) para corrigir valores de datas diferentes.


## Próximos passos

* Coletar salário mínimo, rendimento médio e IPCA de computadores pessoais.
* Conseguir o histórico de preços de hardware.
* Escolher os softwares de cada perfil e levantar os requisitos.
