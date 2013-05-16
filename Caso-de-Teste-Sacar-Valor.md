<table border="5">
<tr><th align="left">Número:</th><th align="left">001</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o processo de saque.</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Validar quantia configurada para saque.</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado e login efetuado.</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. Na tela principal (menu). Clicar no botão “Saque”. 
<p>2. Inserir qualquer valor diferente dos múltiplos de 10.</p>
<p>3. Clicar no botão “Confirmar”.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>O sistema exibe uma mensagem para o usuário de que o valor digitado é incompatível com o emitido pelo Terminal.</td></tr>
</table>

***


<table border="5">
<tr><th align="left">Número:</th><th align="left">002</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o processo de saque.</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Validar função de verificação de saldo.</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado e login efetuado.</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. Na tela principal (menu). Clicar no botão “Saque”. 
<p>2. Inserir qualquer valor acima do saldo disponível.</p>
<p>3. Clicar no botão “Confirmar”.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>O sistema exibe uma mensagem para o usuário de que o valor digitado é maior do que o valor disponível em saldo.</td></tr>
</table>
