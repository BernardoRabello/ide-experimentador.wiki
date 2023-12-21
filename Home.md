# Projeto ide-experimentador

## Grupo 6

- Bernardo Ramalho Rabello (211055218)
- Debora Venturelli Machado (190086238)
- Emanuel de Oliveira Barbosa (211010403)
- Pedro Arthur de Moura Neves (211055352)

## RDoc:

[link para o RDoc](https://drive.google.com/file/d/1nPM0DspzSOx9El0zpUkYJ_r_RAmJCWbv/view?usp=sharing)

## Projeto

- Scrum Master: Pedro Arthur
- Product Owner: Emanuel de Oliveira

- Issue 15: Dado que sou um usuário, quero visualizar dados de velocidade do teste executado.
- Issue 16: Dado que sou um usuário, quero visualizar dados de skills do teste executado.


## Funcionalidades
### Visualizar dados de skills do teste executado
    1. Mostrar análise de resultados sobre as skills nos testes executados: sucesso e falha;
    2. Caso sucesso no item 1, apresentar funcionalidades das skills utilizadas e seus respectivos tempos;
    3. Caso falha no item 1, indicar o erro e interromper execução.
    - Responsáveis: Emanuel de Oliveira e Pedro Arthur

### Visualizar dados de velocidade do teste executado
    1. Mostrar velocidade média dos robôs nos testes executados por meio de gráficos;
    2. Indicar erro caso falte informação sobre a velocidade;
    - Responsáveis: Bernardo Ramalho e Debora Venturelli

## Política de Branching
    - Branch principal
    - Branch de desenvolvimento

## Sprint 2
### Dados de Skill
    1. Lê log de experimento e mostra os dados da skill/tempo do teste executado.
    2. No momento, lê log fixo de exemplo enquanto o banco de dados está vazio.
    - Responsáveis: Pedro Arthur e Emanuel de Oliveira

### Dados de Velocidade
    1. Lê log de experimento e desenha gráfico de velocidades médias.
    2. No momento, lê log fixo de exemplo enquanto o banco de dados está vazio.
    - Responsáveis: Bernardo Ramalho e Debora Venturelli

### Testes
    1. BDD foi mudado para inglês e os testes começaram a ser executados.

## Sprint 3
### Ambiente
    1. A gema SimpleCov foi instalada e mostrou cobertura de 90% das controllers.
    2. A gema RubyCritic foi instalada para análise de complexidade.
    3. Os BDDs com Cucumber foram implementados e testados.
    4. A documentação com RDoc foi criada e detalhada (class GraphController e class VelocityController).

### Dados de Skill
    1. O gráfico de skill foi implementado e mostra a execução das skills de acordo com o tempo de experimento.
    2. As informações agora são adquiridas no Banco de Dados.
    3. Os testes em RSpec para o parser dos logs foi implementado.
    - Responsável: Pedro Arthur

### Dados de velocidade
    1. O gráfico de velocidade foi aperfeiçoado contra bugs.
    2. As informações agora são adquiridas no Banco de Dados.
    3. Os testes em RSpec para o parser dos logs foi implementado.
    - Responsável: Bernardo Rabello