###  Atores
Principal : Cliente

### Sumario
Cadastro de um novo cliente na plataforma.

### Pré-Condições
O cliente não cadastrado deve estar na tela de cadastro.

### Pós-Condições
Uma nova conta é criada para o cliente, bem como uma conta digital para transferência de valores.


***


### Fluxo Principal
1. Cliente solicita o cadastro na tela de login.
2. Uma nova tela com um formulário abaixo é apresentada.
>* Nome Completo;
>* E-mail;
>* Senha e confirmação;
>* CPF;
>* Endereço;
>* Celular.
3. Cliente preenche o formulário.
4. Sistema verifica que realmente se trata de um novo usuário.
5. Sistema sinaliza o fim do cadastro e envia um e-mail de confirmação.

### Fluxo de Exceção
4a. Sistema verifica que já se trata de um usuário cadastrado ou temos alguma diferença entre as senhas apresentadas.<br>
4a2. Sistema destaca os campos que apresentam erro.<br>