Implementação Caixa Eletrônico 
Especificação de Caso de Uso 
UC01.002 
Sacar Valor 
Versão 1.0 

# 1 Descrição 
***
Possibilita o usuário (Cliente) efetuar saques de sua conta corrente, ou conta 
poupança no banco correspondente. 

# 2. Atores
***
imagem

# 3. Pré-Condições 
***
### 3.1 O usuário (Cliente) possuir conta aberta. 
***
Para que um saque seja efetuado, o usuário deverá possuir uma conta 
ligada ao seu nome (corrente ou poupança), além de ter efetuado login 
no terminal (cenário primário do UC01.001 – Efetuar Login).
 
### 3.2 O Caixa Eletrônico (Terminal) deve estar ligado. 
***
O caixa eletrônico deverá estar ligado e “setado” para o modo “Cliente”. 
Conforme descrito no UC02.001 – Ligar Caixa. 

### 3.3 O usuário (Cliente) possuir saldo disponível. 
***
Tanto para conta corrente, quanto para poupança, o usuário (Cliente) 
deverá ter saldo disponível para saque. 

# 4. Pós-Condições 
***
O terminal autoriza o saque, libera o valor solicitado pelo usuário (Cliente), 
debita o valor da conta e imprime um recibo da operação. 
O terminal registrará os dados da operação.

# 5. Requisitos Especiais 
***
Em caso de falha no sistema, ou falha de alguma operação por parte do 
terminal, o mesmo deverá exibir uma explicação e perguntar ao cliente se ele 
deseja realizar outra operação. 

# 6. Fluxo de Eventos 
***
imagem

# 6.1 Cenário Primário 
***
### 6.1.1 Efetuar Saque 
***
Após efetuar o login (UC01.001 – Efetuar Login):
1.  O Usuário (Cliente) solicita a opção de Saque. 
2.  O Terminal solicita a quantia. 
3.  O terminal verifica se a quantia é válida. 
4.  O terminal verifica (junto ao banco e no próprio caixa) se há saldo 
disponível. 
5.  O terminal solicita a senha. 
6.  O usuário informa a senha. 
7.  O terminal libera o valor e imprime o recibo. 

# 6.2 Cenários Secundários
***
### 6.2.1 Quantia inválida 
***
1.  O Usuário solicita a opção de Saque. 
2.  O Terminal solicita a quantia. 
3.  O Usuário insere quantia diferente do que o terminal possui. 
4.  O Terminal informa que a quantia está incorreta. 
5.  Retorna ao passo 2.
 
### 6.2.2 Saldo Indisponível 
***
1.  O Usuário (Cliente) solicita a opção de Saque. 
2.  O Terminal solicita a quantia. 
3.  O Terminal verifica se a quantia é válida. 
4.  O Terminal verifica (junto ao banco) que não há saldo disponível. 
5.  O Terminal informa saldo insuficiente. 

### 6.2.3 Senha Incorreta
***
1.  O Usuário (Cliente) solicita a opção de Saque. 
2.  O Terminal solicita a quantia. 
3.  O terminal verifica se a quantia é válida. 
4.  O terminal verifica (junto ao banco e no próprio caixa) se há saldo 
disponível. 
5.  O terminal solicita a senha. 
6.  O Terminal não valida a senha. 
7.  O Terminal exibe mensagem de erro e solicita a senha 
novamente (passo 5) 
8.  Em caso de 3 tentativas erradas, o Terminal bloqueia o cartão. 

# 7. Fluxo de Navegação 
***
Não há.

# 8. Pontos de Extensão 
***
UC01.001 – Efetuar Login. 

UC02.001 – Ligar Caixa 
