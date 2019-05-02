# 1. Introdução
<p align="justify">Neste documento se encontra a apresentação da arquitetura e práticas recomendadas que serão utilizadas na implementação do sistema bem como restrições seguidas no projeto.<p/>

## 1.1 Análise de Ponto de Função
<p align="justify">Análise de Ponto de Função é uma técnica de medição do tamanho funcional de um software. Essas funções são operações extraídas dos requisitos funcionais gerados a partir da visão do usuário. APF tem por definição medir o que o software faz, e não como ele foi construído, portanto o processo de medição é fundamentado em uma avaliação padronizada dos requisitos lógicos do usuário.<p/>

## 1.2 Objetivo
1. <p align="justify">Controlar o andamento da produtividade de um determinado software. Um sistema pode ter mais de uma equipe envolvida em seu desenvolvimento, é possível avaliar a produtividade de diferentes equipes pela quantidade de Pontos de Função entregados.<p/>
2. <p align="justify">Realizar a medição do tamanho funcional do software e com isso estimar, custo, esforço e prazo. Uma vez realizada a medição ou estimativa dos Pontos de Função totais do sistema é possível utilizar este número para realizar derivações.<p/>
3. <p align="justify">Sabendo o tamanho funcional de um software é possível realizar comparações. Pode ser realizada uma avaliação entre dois ou mais sistemas.<p/>
4. <p align="justify">Com a utilização da técnica é possível tomar decisões do tipo “Make or Buy”, seria a decisão de desenvolver um sistema ou comprar uma solução pronta no mercado. <p/>
5. Utilizar a medida para fundamentar contratos de compra e venda de
softwares ou contratar serviços.

# 2. Como realizar Análise de Ponto de Função
1. Determinar o tipo de contagem
2. Identificar o escopo da contagem e a fronteira da aplicação
3. Contar funções: Tipo dados e Tipo transação
4. Determinar a contagem de pontos de função não ajustados
5. Determinar o valor do fator de ajuste
6. Calcular o número dos pontos de função ajustados

# 3. Requisitos do Sistema
Os requisitos do sistema se encontram explicitados no [Documento de Visão](https://drive.google.com/file/d/1U6rzeMOZ8uUD91tHh12ytepGpDN5u6zE/view) 

# 4. Levantamento dos Pontos de Função

##  4.1 Projeto de desenvolvimento
<p align="justify">É caracterizado como projeto de desenvolvimento, um novo projeto desde a fase de extração de requisitos até a instalação do mesmo. Neste tipo de projeto é contado na análise de ponto de função todas as funcionalidades fornecidas aos usuários até a instalação do sistema, ou seja, funcionalidades de conversão também são contadas.<p/>

## 4.2 Identificação dos requisitos funcionais 
### Cadrastro de novo usuário
