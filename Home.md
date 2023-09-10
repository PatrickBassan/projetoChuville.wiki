# Documentação

## Sumário
1. [Motivação do Projeto](#Motivação-do-Projeto)
1. [Arquitetura do Projeto](#Arquitetura-do-Projeto)
   - [Objetivo](#Objetivo)
   - [Escopo](#Escopo)
   - [Requisitos](#Requisitos)
      - [Requisitos Funcionais](#Requisitos-Funcionais)
      - [Requisitos Não-Funcionais](#Requisitos-Não-Funcionais)
   - [Contexto](#Contexto)
   - [Restrições](#Restrições)
   - [Diagrama C4](#Diagrama-C4)
      - [Geral](#Geral)
      - [Containers](#Containers)
   - [Trade-Offs](#Trade-Offs)
1. [Modelagem de Dados](#Modelagem-de-Dados)
   - W.I.P.
1. [Metodologia de Organização de Tarefas](#Metodologia-de-Organização-de-Tarefas)
   - [Board](#Board)
   - [Abertura de Issues](#Abertura-de-Issues)
   - [Feature Driven Development](#Feature-Driven-Development)
      - [Pacote 1](#Pacote-1)
      - [Pacote 2](#Pacote-2)
      - [Pacote 3](#Pacote-3)

## Motivação do Projeto
Possuímos hoje na cidade de Joinville vários casos de alagamentos causado por fortes chuvas. Os alagamentos, bloqueiam acesso a ruas, o que impede a locomoção de diversas pessoas, assim como invade residências, danificando mobílias. Acredito que a implantação de um sistema capaz de predizer quando esses alagamentos irão ocorrer, poderá ajudar os cidadãos a se preparar com antecedência para esses casos, assim reduzindo o prejuízo em diversas residências.

## Arquitetura do Projeto

### Objetivo
O objetivo da aplicação é facilitar o monitoramento e prevenção contra alagamentos, utilizando sensores de profundidade em rios em conjunto com arduino.

### Escopo
A aplicação irá prever a possibilidade de alagamento em rios onde será instalada. Para isso, ela utilizará uma placa de Arduino junto de sensores de profundidade para medir a profundidade do rio. Também será coletado dados de outros fatores que afetam a probabilidade de alagamentos através do uso de API’s. Todos esses dados serão usados em técnicas de aprendizagem de máquina para prever a probabilidade de alagamentos. Para consulta dos resultados de previsão, será disponibilizado uma página web para consultar a previsão de um horário específico com base num determinado CEP. Também será possível ser notificado via mobile através do aplicativo Telegram.

### Requisitos

#### Requisitos funcionais
- O sistema deve realizar a medição do nível da água do rio;
- O sistema deve buscar dados atmosféricos;
- O sistema deve permitir armazenar os seguintes dados: nível de água, data e hora da medição, precipitação de chuva em um servidor na rede;
- O sistema deve monitorar o nível de água do rio e notificar irregularidades;
- O sistema tem que realizar a predição diária de probabilidade de alagamento;
- O sistema tem que notificar a probabilidade do alagamento;
- Dado um horário e CEP, o sistema deve permitir a consulta de probabilidade de alagamento.

#### Requisitos não-funcionais
- O sistema deve rodar em plataforma web, com responsividade para mobile e tablet;
- O sistema deve possuir respostas rápidas e utilização fácil e intuitiva;
- O sistema deve armazenar os dados em cloud;
- O sistema deve ter um alto nível de confiabilidade;
- O sistema deve ser compatível com as versões mais recentes do Telegram;
- O sistema deve utilizar técnicas de aprendizagem de máquina;
- Os dados essências serão processados localmente (fog computing);
- O sistema deve usar uma placa de arduíno junto de sensores de nível de água e uma placa de rede.

### Contexto
<table>
  <tr>
    <th>Público Alvo</th>
    <td>cidadãos de Joinville, sendo o foco desse grupo aqueles que tem seu dia a dia afetado por alagamentos.</td>
  </tr>
  <tr>
    <th>Nível de Conhecimento do Usuário</th>
    <td>Conhecimento básico quanto ao uso de páginas web é requerido para utilizar a aplicação.</td>
  </tr>
  <tr>
    <th>Estabilidade dos Serviços</th>
    <td>Inicialmente, a aplicação será liberada para um pequeno grupo de testers, portanto não será necessário suportar uma alta carga de usuários. No entanto, os serviços da aplicação devem sempre estar disponíveis para consulta.</td>
  </tr>
  <tr>
    <th>Nível de Uso</th>
    <td>Espera-se um baixo nível de requisições por dia, considerando que não há necessidade de realizar as consultas mais de uma vez no dia.</td>
  </tr>
  <tr>
    <th>Tempo de Resposta</th>
    <td>No geral o site deve ter um tempo de resposta rápido. Não deve demorar mais do que 10 segundos para conferência de probabilidade de alagamento. Alertas a respeito do nível de rio e probabilidade de alagamentos devem ser disparados o mais cedo possível.</td>
  </tr>
  <tr>
    <th>Plataforma</th>
    <td>Plataforma web com responsividade para mobile e tablet, assim como compatibilidade com o Telegram.</td>
  </tr>
</table>

### Restrições
Não faz parte do projeto:
- Realizar previsão meteorológica.
- Controlar o nível de água no rio.

#### Diagrama C4

##### Geral
![c4-1](https://github.com/PatrickBassan/projetoChuville/assets/61787168/e8a5813c-5dc3-4f27-85b6-e992e9d56d10)

##### Containers
![c4-2](https://github.com/PatrickBassan/projetoChuville/assets/61787168/6a098c36-ece8-4455-8f0e-4cfbc93bfa42)


### Trade-Offs
Para a aplicação, serão priorizados os seguintes pontos:
- Confiabilidade:. 
- Usabilidade: Devido ao público alvo abrangente, o uso da aplicação deve ser intuitivo.
- Eficiência: Consultas e notificações não devem ser demoradas.

## Modelagem dos Dados
### Diagrama de fluxo/atividade
### Diagrama de Arquitetura
### Diagrama UML

## Metodologia de Organização de Tarefas

### Board
Para organização das tarefas do projeto, está sendo usado o Kanban Board integrado com o GitHub, ele encontra-se disponível no seguinte link:
- https://github.com/users/PatrickBassan/projects/1

### Abertura de Issues
Antes de abrir uma issue, verifique se já não existe uma aberta para o seu problema, podendo acrescentar informações extras caso seja o caso. Para abertura de novas issues não existe um formato definido, mas recomenda-se que utilize as labels disponíveis e descreva bem o problema, assim como a plataforma em que ocorreu. As labels 'N1', 'N2', 'N3' e 'Pacote' são destinadas para uso exclusivo do gestor do projeto e não devem ser utilizadas na abertura.

É importante também acrescentar na descrição da issue quais os critérios de aceitação para defini-la como concluída.

### Feature Driven Development
Para entrega do projeto, foram criados 3 pacotes contendo as funcionalidades que mais agregam valor ao sistema. Abaixo estão descritos os conteúdos de cada pacote junto das datas de entrega, sendo possível verificar também nas [milestones](https://github.com/PatrickBassan/projetoChuville/milestones) do projeto ou através do [Kanban Board](https://github.com/users/PatrickBassan/projects/1/views/1), filtrando as tarefas por uma das labels: Pacote 1, Pacote 2, Pacote 3.

#### [Pacote 1](https://github.com/PatrickBassan/projetoChuville/milestone/1)
- [Documentação](https://github.com/PatrickBassan/projetoChuville/issues/1)
- [Definição do algoritmo de aprendizagem de máquina](https://github.com/PatrickBassan/projetoChuville/issues/2)
- [Página web para consulta de predição de alagamento](https://github.com/PatrickBassan/projetoChuville/issues/3)
- [Desenvolvimento do banco de dados](https://github.com/PatrickBassan/projetoChuville/issues/5)
- **Data de entrega:** 01/10/2023
#### [Pacote 2](https://github.com/PatrickBassan/projetoChuville/milestone/2)
- [Algoritmo preditor de alagamentos](https://github.com/PatrickBassan/projetoChuville/issues/12)
- [Integração com o Telegram Bot](https://github.com/PatrickBassan/projetoChuville/issues/11)
- [[EPIC] Consultar as previsões de alagamento em um determinado CEP e horário](https://github.com/PatrickBassan/projetoChuville/issues/13)
- **Data de entrega:** 01/11/2023
#### [Pacote 3](https://github.com/PatrickBassan/projetoChuville/milestone/3)
- [Receber notificações com a previsão de alagamento](https://github.com/PatrickBassan/projetoChuville/issues/14)
- [Notificar irregularidades no nível do rio](https://github.com/PatrickBassan/projetoChuville/issues/8)
- [Cancelar alertas falso-positivos](https://github.com/PatrickBassan/projetoChuville/issues/7)
- Data de entrega: 01/12/2023