# TPP - Conceito

## Finalidade

Este projeto pretende unificar todos os transportes públicos de Portugal numa única aplicação, isto é, a unificação de meios de transporte, horários e rotas num único sistema para que o utilizador, neste caso, o viajante consiga mover-se em Portugal com maior facilidade apenas introduzindo o local de partida e o local de chegada.

## Funcionamento

Para que a aplicação possa mostrar a melhor rota entre o ponto A e o ponto B é necessário ter em nossa posse vários tipos de dados como: Regiões, Rotas, Meios de transporte, Operadoras de transporte e Horários. A partir destes dados o nosso algoritmo conseguirá calcular a rota mais eficiente para o utilizador, isto é, que tenha o menor número de mudanças de linha, como também a duração da viagem. Obviamente é necessário também que os dados estejam atualizados conforme comunicado pelas operadoras.

## Obtenção de dados

Geralmente por canais digitais onde as operadoras têm os seus dados publicados. Haverá casos em que as operadoras não tem horários em formatos digitais, aí teremos que fazer uma digitalização dos horários e aplicar um algoritmo de reconhecimento de padrões que extraia os dados por nós, isto para evitar erros humanos na introdução de dados