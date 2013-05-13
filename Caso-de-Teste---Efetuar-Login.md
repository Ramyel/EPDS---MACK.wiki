<table border="5">
<tr><th align="left">Número:</th><th align="left">001</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o processo de login no Terminal de Caixa Eletrônico</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Operações referentes à inserção do Cartão/ Leitor Magnético</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. Usuário insere o Cartão. 
<p>2. O sistema verifica se o cartão foi inserido na posição correta.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>O sistema deverá notificar o usuário de que o cartão está inserido de forma incorreta e irá sugerir que ele insira novamente.</td></tr>
</table>



***


<table border="5">
<tr><th align="left">Número:</th><th align="left">002</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o processo de login no Terminal de Caixa Eletrônico</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Operações referentes à digitação de senha.</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. Usuário insere o Cartão. 
<p>2. O sistema valida o cartão.</p>
<p>3. Digitar a senha com menos caracteres do que o recomendado.</p>
<p>4. Clicar no botão “Entrar”.</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>O sistema deverá notificar o usuário de que a senha está com menos caracteres do que deveria, além de senha incorreta.</td></tr>
</table>


***


<table border="5">
<tr><th align="left">Número:</th><th align="left">003</th></tr>
<tr><th align="left">Caso de Teste:</th>
<td style=text-align: left;">Testar o processo de login no Terminal de Caixa Eletrônico</td></tr>

<tr><th align="left">Objeto de Teste:</th>
<td style=text-align: left>Função do contador de erros</td></tr>

<tr><th align="left">Requisitos:</th>
<td style=text-align: left>Usuário com conta no banco, cartão e senha. Terminal ligado</td></tr>

<tr><th align="left">Caminho:</th>
<td style=text-align: left>Não definido</td></tr>

<tr><th align="left">Criticidade:</th>
<td style=text-align: left>Alta</td></tr>

<tr><th align="left">Procedimentos:</th>
<td>1. Usuário insere o Cartão 
<p>2. O sistema valida o cartão</p>
<p>3. Digitar a senha com menos caracteres ou do que o recomendado</p>
<p>4. Clicar no botão “Entrar”</p>
<p>5. Refazer o processo (3) mais 3 vezes</p>
</td></tr>

<tr><th align="left">Procedimentos Adicionais:</th>
<td> </td></tr>

<tr><th align="left">Resultado Esperado:</th>
<td style=text-align: left>Após 3 tentativas falhas de inserção de senha, o Terminal notifica o usuário e trava o cartão</td></tr>
</table>