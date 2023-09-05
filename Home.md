# Wiki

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

## Arquitetura do Projeto

### Objetivo
Desenvolvimento de uma solução para análise estatística de jogos da loterias da Caixa Econômica Federal.


### Escopo
A aplicação irá possibilitar o cadastro de cartelas para que sejam analisadas e conferidas automaticamente através do próprio sistema.
A análise irá permitir visualizar quantas vezes cada número foi sorteado, quantas vezes a cartela recebeu premiações entre outros dados.
Na parte de gestão temos a possibilidade de cadastrar, editar e excluir cartelas, assim como conferir os resultados de sorteios automaticamente.
A aplicação será em plataforma web (responsivo para mobile e tablet) e os resultados de sorteios serão coletados direto do site da CAIXA utilizando um scrapper.

### Requisitos

#### Requisitos Funcionais
- O sistema deve permitir o cadastro, edição e exclusão de cartelas de jogos.
- O sistema deve permitir a conferência automática de resultados com base nas cartelas cadastradas.
- O sistema deve fornecer dados estatísticos das cartelas cadastradas, tais como: quantidade de vezes que determinado número foi sorteado e histórico de quantidade de acertos obtidos com uma cartela.
- O sistema deve atualizar sua base de resultados de jogos automaticamente, independente de ação do usuário.
- O sistema deve fornecer recomendações de combinações.

#### Requisitos Não-Funcionais
- O sistema deve rodar em plataforma web, com responsividade para mobile e tablet.
- O sistema deve possuir respostas rápidas e utilização fácil e intuitiva.
- O sistema deve armazenar os dados em cloud.
- O sistema deve ter um alto nível de confiabilidade.

### Contexto
<table>
  <tr>
    <th>Público Alvo</th>
    <td>Apostadores de jogos das loterias, sendo esse um grupo composto principalmente por homens na faixa etária de 30 a 64 anos.</td>
  </tr>
  <tr>
    <th>Nível de Conhecimento do Usuário</th>
    <td>Conhecimento básico quanto ao uso de páginas web é requerido para utilizar a aplicação. Conhecimento básico de probabilidade e estatística é opcional, para facilitar o entendimento dos dados estatísticos fornecidos pela aplicação.</td>
  </tr>
  <tr>
    <th>Estabilidade dos Serviços</th>
    <td>Inicialmente, a aplicação será liberada para um pequeno grupo de testers, portanto não será necessário suportar uma alta carga de usuários. O scrapper (módulo responsável por recuperar os resultados do site da Caixa Federal) deve ter um alto nível de confiabilidade e deve ser desenvolvido de modo que em casos de falha na recuperação de dados da CAIXA, não insira registros inconsistentes com a realidade.</td>
  </tr>
  <tr>
    <th>Nível de Uso</th>
    <td>Como apostadores não costumam realizar muitas apostas num único dia, espera-se um baixo nível de requisições por dia, com um aumento de uso nos dias de sorteio de novos jogos.</td>
  </tr>
  <tr>
    <th>Tempo de Resposta</th>
    <td>No geral o site deve ter um tempo de resposta rápido. Não deve demorar mais do que 5 segundos para conferência de resultados de uma cartela específica. Análises estatística devem levar no máximo 30 segundos. Enquanto cadastros e edições cartelas, não devem ultrapassar 1 minuto para salvar as alterações.</td>
  </tr>
  <tr>
    <th>Plataforma</th>
    <td>Plataforma web com responsividade para mobile e tablet.</td>
  </tr>
</table>

### Restrições
Não faz parte do projeto:
- Prever resultados dos sorteios.
- Realizar as apostas através da aplicação.
- Gerenciar sorteios que não sejam da Loteria da Caixa Federal.

#### Diagrama C4

##### Geral
![genal](https://github.com/PatrickBassan/projetoLotecator/blob/main/docs/imgs/c4-level1.png?raw=true)

##### Containers
![containers](https://github.com/PatrickBassan/projetoLotecator/blob/main/docs/imgs/c4-level2.png?raw=true)

### Trade-Offs
Para a aplicação, serão priorizados os seguintes pontos:
- Confiabilidade: O ponto mais importante, pois ao salvar resultados de jogos utilizando o scrapper e/ou conferir resultados das cartelas salvas no sistema, um único número errado irá prejudicar o usuário. 
- Usabilidade: Devido ao público alvo abrangente, o uso da aplicação deve ser intuitivo.
- Eficiência: Como não serão usados dados complexos nas conferências de resultados e análises, a aplicação deve ter um tempo de resposta rápido.

## Modelagem dos Dados
`W.I.P.`

## Metodologia de Organização de Tarefas

### Board
Para organização das tarefas do projeto, está sendo usado o Kanban Board integrado com o GitHub, ele encontra-se disponível no seguinte link:
- https://github.com/users/PatrickBassan/projects/2/views/1

### Abertura de Issues
Antes de abrir uma issue, verifique se já não existe uma aberta para o seu problema, podendo acrescentar informações extras caso seja o caso. Para abertura de novas issues não existe um formato definido, mas recomenda-se que utilize as labels disponíveis e descreva bem o problema, assim como a plataforma em que ocorreu. As labels 'N1', 'N2', 'N3' e 'Package Number' são destinadas para uso exclusivo do gestor do projeto e não devem ser utilizadas na abertura.

É importante também acrescentar na descrição da issue quais os critérios de aceitação para defini-la como concluída.

### Feature Driven Development
Para entrega do projeto, foram criados 3 pacotes contendo as funcionalidades que mais agregam valor ao sistema. Abaixo estão descritos os conteúdos de cada pacote junto das datas de entrega, sendo possível também verificar através do Kanban Board, filtrando as tarefas pela label 'Pacote X', sendo X o número do pacote desejado.

#### Pacote 1
- [Como usuário, eu gostaria que os resultados de sorteios fossem atualizados automaticamente, para me fornecer comodidade.](https://github.com/PatrickBassan/projetoLotecator/issues/4)
- Data de entrega: 29/09/2023
#### Pacote 2
- [Como usuário, eu gostaria de poder conferir meus acertos automaticamente, para que eu possa economizar tempo conferindo os resultados.](https://github.com/PatrickBassan/projetoLotecator/issues/5)
- [Como usuário, eu gostaria de gerenciar as cartelas de jogos, para permitir a correção automática.](https://github.com/PatrickBassan/projetoLotecator/issues/6)
- Data de entrega: 27/10/2023
#### Pacote 3
- [Como usuário, eu gostaria de poder consultar quantas vezes cada número foi sorteado, para que possa descobrir quais são os números mais sorteados.](https://github.com/PatrickBassan/projetoLotecator/issues/7)
- [Como usuário, eu gostaria de consultar quantas vezes minha cartela foi sorteada, para ter uma noção das chances do resultado se repetir.](https://github.com/PatrickBassan/projetoLotecator/issues/8)
- [Como usuário, eu gostaria de cadastrar diferentes combinações de cartelas, para que eu possa avaliar quais apostas efetuar.](https://github.com/PatrickBassan/projetoLotecator/issues/9)
- Data de entrega: 01/12/2023