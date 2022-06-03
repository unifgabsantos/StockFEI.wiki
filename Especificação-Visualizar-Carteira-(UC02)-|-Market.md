###  Atores
Principal : Cliente

Secundário : Broker

### Sumario
Cadastro de um novo cliente na plataforma.

### Pré-Condições
O cliente entrar na tela de visualização de carteira.

### Pós-Condições
A carteira atualizada do cliente é mostrada.


***


### Fluxo Principal
1. Cliente entra na tela de visualização da carteira.
2. Broker envia todas as informações referentes a carteira atual do cliente.
3. Sistema mostra a carteira atualizada do cliente.

### Fluxo de Exceção
3a. Broker sinaliza que a carteira do cliente está vazia.

3a2. Sistema sinaliza que não há nada na carteira no momento.
