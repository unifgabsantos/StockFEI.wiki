###  Atores
Principal : Cliente
Secundário : Broker

### Sumario
Processo de cancelamento de ordem que ainda não foi executada.

### Pré-Condições
Cliente estar na tela de negociações.

### Pós-Condições
A ordem é cancelada.


***


### Fluxo Principal
1. Na tela de negociações, ir para a aba de ordens em execução.
2. Cliente seleciona a ordem que deseja cancelar.
3. Cliente solicita o cancelamento da ordem.
4. Sistema envia a solicitação de cancelamento ao Broker.
5. Sistema recebe a confirmação do cancelamento.
6. Sistema notifica ao cliente que o cancelamento foi efetuado.

### Fluxo de Exceção
5a. Broker retorna que a ordem não pôde ser cancelada e o motivo.<br>
5a2. Sistema notifica o cliente e retorna para etapa 1.<br>





