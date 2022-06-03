###  Atores
Principal : Cliente

### Sumario
Procedimento para o cliente solicitar saque de um valor disponível para retirada.

### Pré-Condições
Estar com login efetuado e possuir um valor para saque.

### Pós-Condições
O valor é retirado da carteira e transferido para a conta desejada.

***

### Fluxo Principal
1. Na tela de visualização de carteira, o cliente solicita saque de um valor.
2. O sistema mostra o valor disponível para saque.
3. O cliente insere o valor que deseja efetuar o saque.
4. O sistema solicita a conta para qual se deseja transferir.
5. O sistema transfere o valor para a conta informada.
6. O valor transferido é descontado da carteira do cliente.

### Fluxo de Exceção
4a. O valor solicitado para saque não está disponível.<br>
4a2. Cliente volta para etapa 2.<br>





