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


***

<table>
<tbody><tr>
<th colspan="2" style="text-align:center;width:100%;"><span class="collapseButton"></span>
<div style="float:left; width:6em; vertical-align:middle; text-align:left;">
<div class="noprint plainlinksneverexpand navbar" style="background:none; padding:0; font-weight:normal;;border:none;; font-size:xx-small;"></span></a></span></div>
</div>
<span class="" style="font-size:170%;"><a href="https://github.com/Ramyel/EPDS---MACK/wiki/Documenta%C3%A7%C3%A3o-Projeto-de-Implementa%C3%A7%C3%A3o-de-Software-para-um-Caixa-Eletr%C3%B4nico" title="Documentação Projeto Caixa Eletrônico" class="mw-redirect">Documentação Projeto Caixa Eletrônico</a></span></th>
</tr>
<tr>
<th class="" style="white-space:nowrap;background:#ddddff;text-align:right;">Casos de Uso</th>
<td colspan="1" class="" style="text-align:left;width:100%;font-size:95%;"><a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC01.001---Efetuar-Login" title="UC01.001   Efetuar Login">UC01.001   Efetuar Login</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC01.002-Sacar-Valor" title="UC01.002 Sacar Valor">UC01.002 Sacar Valor</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC01.003-Efetuar-Dep%C3%B3sito" title="UC01.003 Efetuar Depósito">UC01.003 Efetuar Depósito</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC01.004-Efetuar-Transfer%C3%AAncia" title="UC01.004 Efetuar Transferência">UC01.004 Efetuar Transferência</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC01.005-Efetuar-Consulta" title="UC01.005 Efetuar Consulta">UC01.005 Efetuar Consulta</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC02.001-Ligar-Terminal" title="UC02.001 Ligar Terminal">UC02.001 Ligar Terminal</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/UC02.002-Manter-Terminal" title="UC02.002 Manter Terminal">UC02.002 Manter Terminal</a>
</td>
	<tr>
<th class="" style="white-space:nowrap;background:#ddddff;text-align:right;">Diagramas de Sequência</th>
<td colspan="1" class="" style="text-align:left;width:100%;font-size:95%;"><a href="https://github.com/Ramyel/EPDS---MACK/wiki/Diagrama-de-sequ%C3%AAncia:-Efetuar-login." title="Efetuar Login">Efetuar Login</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Diagrama-de-sequ%C3%AAncia:-Efetuar-consulta." title="Efetuar Consulta">Efetuar Consulta</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Diagrama-de-sequ%C3%AAncia:-Sacar-valor." title="Efetuar Saque">Efetuar Saque</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Diagrama-de-sequ%C3%AAncia:-Efetuar-dep%C3%B3sito." title="Efetuar Depósito">Efetuar Depósito</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Diagrama-de-sequ%C3%AAncia:-Efetuar-pagamento." title="Efetuar Pagamento">Efetuar Pagamento</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Diagrama-de-sequ%C3%AAncia:-Efetuar-transfer%C3%AAncia." title="Efetuar Transferência">Efetuar Transferência</a>
	</tr>
<tr>
<th class="" style="white-space:nowrap;background:#ddddff;text-align:right;">Casos de Teste</th>
<td colspan="1" class="" style="text-align:left;width:100%;font-size:95%;">
<<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Caso-de-Teste---Efetuar-Login" title="Efetuar Login">Efetuar Login</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Caso-de-Teste-Efetuar-Consulta" title="Efetuar Consulta">Efetuar Consulta</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Caso-de-Teste-Sacar-Valor" title="Efetuar Saque">Efetuar Saque</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Caso-de-Teste-Efetuar-Dep%C3%B3sito" title="Efetuar Depósito">Efetuar Depósito</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Caso-de-Teste-Efetuar-Pagamentos" title="Efetuar Pagamento">Efetuar Pagamento</a>
<span style="font-weight:bold;">&nbsp;·</span> 
<a href="https://github.com/Ramyel/EPDS---MACK/wiki/Caso-de-Teste-Efetuar-Transfer%C3%AAncia" title="Efetuar Transferência">Efetuar Transferência</a>
	</tr>


</tr>
</tbody></table>