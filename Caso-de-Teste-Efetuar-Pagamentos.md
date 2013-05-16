<table border="5">
<tr><th align="left">Número:</th><th align="left">001</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o Processo de efetuar pagamentos</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Validar o processo de pagamentos</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado e login efetuado</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. O Usuário (Cliente) solicita a opção para Pagamentos. 
<p>2. O Terminal solicita os dados do boleto.</p>
<p>3. O Usuário insere os dados referentes ao boleto.</p>
<p>4. O Terminal valida os dados e carrega as informações.</p>
<p>5. O Terminal solicita a senha do cartão para efetuar o pagamento.</p>
<p>6. O Usuário (Cliente) insere a senha.</p>
<p>7. O Terminal efetua o pagamento e emite o recibo.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>Se o Usuário digitar alguma informação incorreta referente aos dados da conta, o Sistema deverá informá-lo sobre esta operação e solicitar que os dados sejam inseridos novamente.</td></tr>
</table>

***

<table border="5">
<tr><th align="left">Número:</th><th align="left">002</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o Processo de efetuar consulta</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Validar a consulta do saldo do cliente</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado e login efetuado</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Média</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. O Usuário (Cliente) solicita a opção para Pagamentos.
<p>2. O Terminal solicita os dados do boleto.</p>
<p>3. O Usuário insere os dados referentes ao boleto.</p>
<p>4. O Terminal valida os dados e carrega as informações.</p>
<p>5. O Terminal solicita a senha do cartão para efetuar o pagamento.</p>
<p>6. O Usuário (Cliente) insere a senha.</p>
<p>7. O Terminal informa que não há saldo disponível para utilização e encerra a operação.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>Se o Usuário digitar alguma informação incorreta referente aos dados da conta, o Sistema deverá informá-lo sobre esta operação e solicitar que os dados sejam inseridos novamente.</td></tr>
</table>
