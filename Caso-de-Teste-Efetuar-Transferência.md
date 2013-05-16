<table border="5">
<tr><th align="left">Número:</th><th align="left">001</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o Processo de efetuar transferências</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Validar o processo de transferências para determinada conta</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão, senha e números das contas que serão utilizadas. Terminal ligado e login efetuado</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. O Usuário (Cliente) solicita a opção para Transferência. 
<p>2. O Terminal solicita os dados da conta a que irá receber o valor.</p>
<p>3. O Usuário insere os dados referentes à conta.</p>
<p>4. O Terminal valida os dados da conta e carrega as informações.</p>
<p>5. O Terminal solicita o valor a ser transferido.</p>
<p>6. O Usuário (Cliente) insere o valor.</p>
<p>7. O Terminal efetua a transferência e emite o recibo.</p>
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
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. O Usuário (Cliente) solicita a opção para Transferência. 
<p>2. O Terminal solicita os dados da conta a que irá receber o valor.</p>
<p>3. O Usuário insere os dados referentes à conta.</p>
<p>4. O Terminal não valida os dados da conta.</p>
<p>5. Terminal exibe mensagem de erro e retorna ao passo 2.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>Se o Usuário digitar alguma informação incorreta referente aos dados da conta, o Sistema deverá informá-lo sobre esta operação e solicitar que os dados sejam inseridos novamente.</td></tr>
</table>


***

