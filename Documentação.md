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
1. [Modelagem dos Dados](#Modelagem-dos-Dados)
   - [Diagrama ER de banco de dados](#Diagrama-ER-de-banco-de-dados)
   - [Diagrama de atividade](#Diagrama-de-atividade)
   - [Diagrama de Arquitetura](#Diagrama-de-Arquitetura)
1. [Metodologia de Organização de Tarefas](#Metodologia-de-Organização-de-Tarefas)
   - [Kanban Board](#Kanban-Board)
   - [Abertura de Issues](#Abertura-de-Issues)
   - [Feature Driven Development](#Feature-Driven-Development)
      - [Pacote 1](#Pacote-1)
      - [Pacote 2](#Pacote-2)
      - [Pacote 3](#Pacote-3)
1. [Roadmap](#Roadmap)
1. [Monitoramento da Aplicação](#Monitoramento-da-Aplicação)

## Motivação do Projeto
Atualmente, a cidade de Joinville enfrenta um desafio significativo relacionado a alagamentos provocados por chuvas intensas. Esses incidentes não apenas bloqueiam o acesso às ruas, causando sérios transtornos na mobilidade da população, mas também invadem residências, resultando em danos materiais consideráveis.

Nesse contexto, acredito que a implementação de um sistema de previsão de alagamentos pode desempenhar um papel crucial. Esse sistema teria a capacidade de antecipar a ocorrência desses eventos climáticos, permitindo que os cidadãos se preparem com antecedência. Isso, por sua vez, contribuiria significativamente para a redução dos prejuízos materiais nas residências da cidade, oferecendo maior segurança e tranquilidade aos moradores.

## Arquitetura do Projeto

### Objetivo
O objetivo da aplicação é facilitar o monitoramento e prevenção contra alagamentos, utilizando sensores de profundidade em rios em conjunto com arduino.

### Escopo
A aplicação terá a capacidade de antecipar a ocorrência de alagamentos em áreas próximas aos rios onde estiver instalada. Para realizar essa previsão, será empregada uma combinação de tecnologias avançadas.

Inicialmente, com o uso de uma placa Arduino em conjunto com sensores de profundidade para monitorar de maneira precisa a altura do nível do rio. Além disso, serão coletados dados relevantes de diversos outros fatores que têm influência direta sobre a probabilidade de alagamentos, utilizando APIs específicas.

Todos esses dados serão cuidadosamente processados e aplicados em técnicas de aprendizagem de máquina, com o objetivo de calcular de forma precisa a probabilidade de ocorrerem alagamentos em determinados momentos.

Para fornecer acesso fácil às previsões, será fornecido uma página web que permitirá aos usuários consultar as previsões para horários específicos com base no código de endereçamento postal (CEP) de sua localização. Além disso, disponibilizaremos um bot no aplicativo Telegram que enviará notificações em tempo real aos usuários, mantendo-os informados sobre as condições e riscos de alagamento em suas áreas, assim como possibilitando a consulta de previsões.

Essas medidas visam fornecer uma previsão mais precisa e acessível sobre alagamentos, ajudando a comunidade a se preparar de forma eficaz e, assim, reduzir os impactos negativos desses eventos.

Para controle de previsões falso-positivas, será possível manipuar as mesmas através do menu de gestão da página web. Esse o qual oferece a possibilidade de inserir e editar previsões, assim como excluir.

### Requisitos

#### Requisitos funcionais
- O sistema deve realizar a medição do nível da água do rio;
- O sistema deve buscar dados atmosféricos;
- O sistema deve monitorar o nível de água do rio e notificar irregularidades;
- O sistema tem que realizar a predição diária de probabilidade de alagamento;
- O sistema tem que notificar a probabilidade do alagamento;
- O sistema deve permitir a disparada de alertas sob medida;
- O sistema deve permitir o cancelamento de previsões falso-positivas;
- Dado um período do dia e CEP, o sistema deve permitir a consulta de probabilidade de alagamento.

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
    <td>População de Joinville, sendo o foco desse grupo aqueles que tem seu dia a dia afetado por alagamentos.</td>
  </tr>
  <tr>
    <th>Nível de Conhecimento do Usuário</th>
    <td>Conhecimento básico quanto ao uso de páginas web é requerido para utilizar a aplicação.</td>
  </tr>
  <tr>
    <th>Estabilidade dos Serviços</th>
    <td>Inicialmente, a aplicação será liberada para um pequeno grupo de testers, portanto não será necessário suportar uma alta carga de usuários, no entanto deve existir uma preparação para um aumento de usuários após a liberação do sistema. Os serviços da aplicação devem sempre estar disponíveis para consulta.</td>
  </tr>
  <tr>
    <th>Nível de Uso</th>
    <td>Espera-se um baixo nível de requisições ao dia por usuário, considerando que não há necessidade de realizar as consultas mais de uma vez no dia. No entanto, espera-se um número elevado de usuários por dia após a fase de teste do sistema.</td>
  </tr>
  <tr>
    <th>Tempo de Resposta</th>
    <td>No geral o site deve ter um tempo de resposta rápido. Não deve demorar mais do que 10 segundos para conferência de probabilidade de alagamento. Alertas a respeito do nível de rio e probabilidade de alagamentos devem ser disparados o mais cedo possível.</td>
  </tr>
  <tr>
    <th>Plataforma</th>
    <td>Plataforma web com responsividade para mobile e tablet, assim como notificações via Telegram.</td>
  </tr>
</table>

### Restrições
Não faz parte do projeto:
- Realizar previsão meteorológica.
- Controlar o nível de água no rio.

### Diagrama C4

#### Geral
![c4-1](https://github.com/PatrickBassan/projetoChuville/assets/61787168/e8a5813c-5dc3-4f27-85b6-e992e9d56d10)

#### Containers
![266801681-6a098c36-ece8-4455-8f0e-4cfbc93bfa42](https://github.com/PatrickBassan/projetoChuville/assets/61787168/05197d33-1bcf-4051-bd7a-4b2e7150bf1f)


### Trade-Offs
Para a aplicação, serão priorizados os seguintes pontos:
- Confiabilidade: Serão implementados procedimentos para garantir que o sistema produza previsões consistentes e alinhadas com a realidade. Além disso, a capacidade de cancelar previsões e enviar alertas personalizados será um recurso importante para garantir a confiabilidade. 
- Usabilidade: Dado o amplo público-alvo da aplicação, a experiência do usuário deve ser o mais intuitiva e descomplicada possível. A interface será projetada de maneira a permitir que qualquer pessoa, independentemente do seu nível de habilidade tecnológica, possa utilizá-la com facilidade.
- Funcionalidade: Como meta foi definido um nível mínimo de acurácia de 70% para as previsões geradas pela aplicação. Para alcançar essa meta, serão empregadas técnicas avançadas de aprendizagem de máquina e validação de dados. Com um compromisso com a funcionalidade significa que os usuários podem contar com previsões confiáveis e precisas para tomar decisões informadas e seguras em relação a alagamentos.

## Modelagem dos Dados
### Diagrama ER de banco de dados
![267172423-e0add2f2-2c42-4ba1-8b71-21c110bc84b0](https://github.com/PatrickBassan/projetoChuville/assets/61787168/dee4e3c7-338f-4fb4-9828-c82123ef014e)


### Diagrama de atividade
![Atividade Chuville](https://github.com/PatrickBassan/projetoChuville/assets/61787168/a58c5adb-1ff7-4512-8f05-28cfb29f6ff5)

### Diagrama de Arquitetura
![arquitetura(1)](https://github.com/PatrickBassan/projetoChuville/assets/61787168/d5cbc5c1-697f-468c-a8e0-c431ceca79e7)

## Metodologia de Organização de Tarefas

### Kanban Board
Para organização das tarefas do projeto, está sendo utilizado o Kanban Board integrado com o GitHub, ele encontra-se disponível no seguinte link:
- https://github.com/users/PatrickBassan/projects/1

No board é possível visualizar os cards de cada tarefa e seu respectivo título. Clicando sobre o mesmo é possível verificar a descrição da tarefa, com seus critérios de aceitação e histórias de usuário quando aplicável. As tarefas também possuem labels para identificar de qual entrega fazem parte. 

As labels N1, N2 e N3 são utilizadas para avaliação do PAC. Enquanto as labels Pacote 1, Pacote 2 e Pacote 3 identificam de qual pacote a tarefa faz parte e servem para avaliação do portfólio.

### Abertura de Issues
Antes de criar uma nova issue, por favor, verifique se já existe uma semelhante em aberto para seu problema. Caso você tenha informações adicionais relevantes a serem incluídas, sinta-se à vontade para complementar a solicitação existente.

No caso da abertura de uma nova solicitação, não há um formato rígido a ser seguido, mas recomendamos que você utilize as etiquetas disponíveis e forneça uma descrição abrangente do problema, incluindo detalhes sobre a plataforma em que ele ocorreu.

Por favor, evite o uso das etiquetas 'N1', 'N2', 'N3' e 'Pacote', uma vez que são exclusivas para uso do gestor do projeto e não devem ser aplicadas ao criar uma solicitação.

Além disso, é fundamental que você inclua na descrição da solicitação os critérios de aceitação específicos que definirão quando ela será considerada concluída. Isso garantirá uma compreensão clara das expectativas e ajudará na avaliação adequada do progresso e da conclusão do trabalho.

### Feature Driven Development
Para a entrega deste projeto, foi acordado a entrega de três pacotes distintos, cada um contendo as funcionalidades que proporcionam o maior valor ao sistema. A seguir, apresento os detalhes de cada um desses pacotes, juntamente com suas datas previstas de entrega. Você também pode acompanhar o progresso do projeto nas [milestones](https://github.com/PatrickBassan/projetoChuville/milestones) ou utilizar o [Kanban Board](https://github.com/users/PatrickBassan/projects/1/views/1), filtrando as tarefas com base nas etiquetas: "Pacote 1", "Pacote 2" e "Pacote 3".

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
- [Incluir/Editar previsões manualmente](https://github.com/PatrickBassan/projetoChuville/issues/22)
- [Criar barra de navegação para as páginas de consulta e gestão](https://github.com/PatrickBassan/projetoChuville/issues/26)
- [Cancelar alertas falso-positivos](https://github.com/PatrickBassan/projetoChuville/issues/7)
- **Data de entrega:** 27/11/2023

Existem outros Issues e Pacotes que não fazem parte da entrega, mas que serão trabalhadas, para isso temos o Roadmap abaixo.

### Roadmap
#### [Pacote 4](https://github.com/PatrickBassan/projetoChuville/milestone/4)
- [Redução do número de Issues no Sonar](https://github.com/PatrickBassan/projetoChuville/issues/27)
- [Paginar a grid](https://github.com/PatrickBassan/projetoChuville/issues/30)
- [Notificar irregularidades no nível do rio](https://github.com/PatrickBassan/projetoChuville/issues/8)
- [Integração do arduino na predição](https://github.com/PatrickBassan/projetoChuville/issues/21)
- **Data de entrega:** 30/01/2024

#### Pacote 5
- [Autenticação de usuário](https://github.com/PatrickBassan/projetoChuville/issues/6)
- [Melhorias no modelo preditor](https://github.com/PatrickBassan/projetoChuville/issues/29)
- **Data de entrega:** Indefinida

### Monitoramento da Aplicação
Para monitoramento do status da aplicação são utilizados dois serviços diferentes, BetterStack e Herokou. O acesso dessas ferramentas é privada, o que impossibilita o compartilhamento de um link, portanto segue anexo uma breve descrição junto de evidências do uso:
- BetterStack -> possibilita acompanhar tempo de disponibilidade da página web e notifica quando ocorrem quedas ou outros problemas.

![image](https://github.com/PatrickBassan/projetoChuville/assets/61787168/ebe56e77-7328-477a-a55f-096111355557)


- Heroku -> Métricas do próprio host do backend, permitem monitorar tempo de resposta, uso de memória, eventos disparados, entre outros pontos.

![image](https://github.com/PatrickBassan/projetoChuville/assets/61787168/6308d321-2ccf-4f75-81ec-864cf6a0abb5)
![image](https://github.com/PatrickBassan/projetoChuville/assets/61787168/51579033-acb3-4215-b711-7bcd46e9212b)

