# Roadmap

### Nota

Lê primeiro a página [TPP Conceito](https://github.com/glaand/tpp/wiki/TPP---Conceito) para poderes compreender o conceito do projeto.

### Roadmap para MVP

- [ ] [Diagrama ER (Com base no formato de dados: GTFS)](https://github.com/glaand/tpp/issues/6)
1. - [ ] Esboço do diagrama ER
2. - [ ] Discussão do diagrama ER (4 Colaboradores)
3. - [ ] Aplicação do diagrama ER

***

- [ ] População de dados estáticos
1. - [ ] Todos os distritos de Portugal
2. - [ ] Todos os concelhos de Portugal e os seus respetivos Foreign Keys, neste caso o modelo: District
3. - [ ] Todas as localidades de Portugal e os seus respetivos Foreign Keys, neste caso o modelo: Community

***

- [ ] População de dados dinâmicos **[1/2]**
    1. - [ ] Fetch automático de todas as operadores de transportes públicos em Portugal (apenas dados públicos)
        1. - [ ] População no modelo: Company

- [ ] População de dados dinâmicos **[2/2]** (Dependente do Diagrama ER)
    1. - [ ] Fetch automático dos dados GTFS da CP (Comboios de Portugal) (apenas dados públicos)
        1. - [ ] Caso necessário converter os dados para GTFS
        2. - [ ] População dos dados em GTFS para os modelos correspondentes
    2. - [ ] Fetch automático dos dados GTFS da [Transporlis](http://www.transporlis.pt/) (apenas dados públicos)
        1. - [ ] Caso necessário converter os dados para GTFS
        2. - [ ] População dos dados em GTFS para os modelos correspondentes

***

- [ ] Index building da base de dados
    1. - [ ] Meter Haystack em sintonia com o Elasticsearch
        1. - [ ] Criação de IndexClass (indexes.SearchIndex, indexes.Indexable) para cada modelo
- [ ] Criação do Schema de todos os modelos para o GraphQL (Graphene)  
    1. - [ ] Limite de profundidade: max depth of unique nested items

***

- [ ] Documentação dos Endpoints (GraphQL) -- _REST não vai estar disponível_
- [ ] Testing [FINAL STEP]
    1. - [ ] Unit tests
    2. - [ ] Functional tests
    3. - [ ] White-Box tests
***

- BIG FAT RELEASE (_Motivation video:_ https://www.youtube.com/watch?v=c23OBLQFcCw)