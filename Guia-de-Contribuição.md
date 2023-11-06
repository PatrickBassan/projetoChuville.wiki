## Sumário
1. [Regras de Desenvolvimento](#Regras-de-Desenvolvimento)
    - [Fluxo de desenvolvimento](#Fluxo-de-desenvolvimento)
    - [Regras para Commit](#Regras-para-Commit)
    - [Regras para Pull Request](#Regras-para-Pull-Request)
    - [Regras estáticas de código](#Regras-estáticas-de-código)
    - [Padrão de testes](#Padrão-de-testes)
    - [Sonar Cloud](#Sonar-Cloud)
    - [Troubleshooting](#Troubleshooting)

## Regras de Desenvolvimento
Primeiramente, obrigado por considerar contribuir para este projeto. 😄

Antes de contribuir, peço que leia as seguintes regras com atenção. Caso possua alguma dúvida ou sugestões utiliza o canal de [discussões](https://github.com/PatrickBassan/projetoChuville/discussions).

### Fluxo de desenvolvimento
O projeto utiliza um fluxo simplificado do gitflow, no qual temos apenas as branchs main e dev.
- Branch main: Sempre está em deploy.
- Branch dev: Branch de desenvolvimento, todos as branches devem ser criadas a partir dela, tendo os PR direcionados para a mesma. Ao final da entrega de um Pacote é feito o merge da dev com a main.

O nome de uma branch criada a partir da dev, deve utilizar o termo "Issue-" junto do número da issue em questão.

Exemplos de uso:
```
# Criando uma nova branch a partir da dev
git checkout dev
git pull
git checkout -b Issue-1
git push Issue-1
```

```
# Realizando alguns commits
git commit -m "Issue-1: Hotfix1"
git commit -m "Issue-1: Hotfix2"
git push my_branch
```

```
# Recuperando alterações da dev quando necessário
git checkout dev
git pull
git checkout my_branch
git rebase dev
git push -f my_branch
```

### Regras para Commit
Todos os commits devem possuir comentários, contendo o "nome da branch:" mais uma breve descrição da alteração.
Por exemplo:
```
git commit -m "Issue-1: Criando testes unitários"
```

### Regras para Pull Request
Antes de enviar um PR, por favor, confirme se você está atribuído à tarefa em uma issue no GitHub.

- Se um problema relevante já existir, discuta sobre ele nos comentários da issue e peça para ser atribuído a si mesmo no GitHub.
- Se nenhuma issue relevante existir, abra uma nova (lembre de seguir as indicações da [wiki](https://github.com/PatrickBassan/projetoChuville/wiki/Documenta%C3%A7%C3%A3o#Abertura-de-Issues)) e solicite para ser atribuído a si mesmo no GitHub.

Prossiga com um PR somente depois de ser atribuído. Na descrição do mesmo, inclua uma breve descrição do escopo da alteração, o impacto, um roteiro de testes quando aplicável e critérios de aceitação. [Aqui](https://github.com/PatrickBassan/projetoChuville/blob/main/Modelo_PR.md) disponibilizo um modelo a descrição de Pull Requests.

### Regras estáticas de código
Busque utilizar dos conceitos do Clean Code, principalmente a respeito das regras de:
- Nomes
- Funções/Métodos
- Comentários
- Entendimento de código
 
Utilize de comentários para:
- Descrever o que uma função/método faz.
- Facilitar o entendimento gambiarras e decisões complexas.
- Referências de código externo.

Não utilize comentários para:
- Descrever coisas simples como: "contador", "aqui começa o loop", etc.

Leia o seguinte artigo caso deseje se aprofundar mais nos conceitos: [Clean Code - Guia e Exemplos](https://balta.io/artigos/clean-code#um-c%C3%B3digo-bom-%C3%A9-expressivo)

### Padrão de testes
Todas alterações de código devem possuir testes unitários caso aplicável. É exigido uma cobertura de pelo menos 70% do código.

### Sonar Cloud
https://sonarcloud.io/project/overview?id=PatrickBassan_projetoChuville

### Troubleshooting
`WIP`