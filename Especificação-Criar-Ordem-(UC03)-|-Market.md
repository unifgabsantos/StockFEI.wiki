###  Atores
Principal : Cliente
Secundário : Broker

### Sumario
Negociação de ações feito por meio do Market e executada pelo Broker.

### Pré-Condições
Cliente estar na tela de negociações.

### Pós-Condições
Solicitação de criação de ordem é enviada ao Broker.


***


### Fluxo Principal
1. Cliente entra na tela de negociações.
2. Cliente busca por um empresa através de seu código (ID).
3. Sistema abre a tela de negociação para aquela empresa.
4. Cliente solicita uma OC ou OV.
5. A ordem é enviada para o Broker.
6. Broker retorna que é uma negociação válida.
7. Broker retorna que a ordem foi executada.

### Fluxo de Exceção
3a. Sistema não encontra o ID da empresa.

3a2. Cliente retorna para a etapa 2.


***


5a. Sistema retorna que a negociação não é valida devido saldo insuficiente para execução da ordem.

5a2. Cliente retorna para a etapa 3.

5b. Sistema retorna que a negociação não é válida pelo motivo de o cliente não possuir as ações especificadas para venda.

5b2. Cliente retorna para a etapa 3.


