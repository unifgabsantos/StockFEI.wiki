###  Atores
Principal : Cliente<br>
Secundário : Broker<br>

### Sumario
Negociação de ações feito por meio do Market e executada pelo Broker.

### Pré-Condições
Cliente estar na tela de negociações.

### Pós-Condições
Solicitação de criação de ordem é enviada ao Broker.


***


### Fluxo Principal
1. Cliente entra na tela de negociações.<br>
2. Cliente busca por um empresa através de seu código (ID).<br>
3. Sistema abre a tela de negociação para aquela empresa.<br>
4. Cliente solicita uma OC ou OV.<br>
5. A ordem é enviada para o Broker.<br>
6. Broker retorna que é uma negociação válida.<br>
7. Broker retorna que a ordem foi executada.<br>

### Fluxo de Exceção
3a. Sistema não encontra o ID da empresa.<br>
3a2. Cliente retorna para a etapa 2.<br>

***


5a. Sistema retorna que a negociação não é valida devido saldo insuficiente para execução da ordem.<br>
5a2. Cliente retorna para a etapa 3.<br>

5b. Sistema retorna que a negociação não é válida pelo motivo de o cliente não possuir as ações especificadas para venda.<br>
5b2. Cliente retorna para a etapa 3.<br>


