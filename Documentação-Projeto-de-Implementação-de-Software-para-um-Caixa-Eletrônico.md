Este documento tem por finalidade a padronização das informações referentes à primeira versão do desenvolvimento do software para um Caixa Eletrônico multibanco.

# 1. Público Alvo
Esta documentação destina-se aos Gerentes de Projeto, Analista de Sistemas, Programadores e Testadores de Software, uma vez que todos têm que possuir o conhecimento para o desenvolvimento de tal sistema.

# 2. Escopo do Projeto 
O programa irá controlar um caixa eletrônico multibanco, onde irá realizar serviços como saques, depósitos, pagamentos, transferências, consultas e impressão de comprovantes. 
O programa irá atuar com um login (acesso) de cada vez através da validação da conta e senha do usuário (cliente) realizada pela inserção do cartão no caixa. 

Seguem algumas condições sobre o funcionamento do programa: 
- O cliente só poderá sacar dinheiro após a verificação da conta juntamente com a confirmação/liberação do banco. E com esta mesma condição, o cliente poderá realizar um depósito para qualquer conta através do envelope, sendo necessário o preenchimento a mão dos dados no envelope para pós-conferência de um funcionário do banco. 
- O cliente poderá realizar transferência entre contas válidas. 
- O cliente poderá realizar consultas de saldos. 
- E o cliente poderá cancelar qualquer operação apertando a tecla cancelar. 

O programa do caixa comunicará cada operação realizada pelo cliente para o banco obtendo a confirmação de que foi permitido realizar a operação desejada.

Caso o cliente errar a senha ou o banco determinar que a senha é inválida, o cliente será obrigado a voltar a digitar a senha. Se mesmo depois de 3 tentativas o cliente não conseguir, a operação será cancelada e o cliente terá que entrar em contato com o banco para alterar a senha, pois não será possível realizar esse procedimento pelo caixa eletrônico. O caixa eletrônico vai disponibilizar um recibo para cada operação realizada com sucesso. Neste recibo irão constar informações como data e hora, tipo de operação, conta e etc. 

O caixa terá um interruptor de chave que irá permitir que um operador inicie ou pare o serviço do caixa. Depois de liga, o operador deve digitar o valor total de dinheiro presente no caixa. A máquina só poderá ser desligada quando não estiver em uso com um cliente. Quando o interruptor for desligado, o operador poderá remover envelopes de depósito e recarregar a máquina com dinheiro, etc. O programa do caixa também irá manter um log de atividade para verificar ambigüidades ou resolver problemas decorrentes de falha de hardware no meio de uma operação. As inscrições serão feitas no log quando o caixa eletrônico for iniciado e desligado. As entradas de log podem conter números de cartões e valores, mas nunca irá conter uma senha.

# 3. Atores do Projeto

<table border="5">
<tr><th align="left">Ator</th>
<th align="left">Função</th> </tr>
<tr><th align="left"><img src = "http://farm8.staticflickr.com/7373/8720499519_2c1ce6ac90_m.jpg"></th>
<td style=text-align: left;"> Irá utilizar o caixa eletrônico de acordo com a necessidade e efetuará as operações nele contidos</td></tr>
<tr><th align="left"><img src = "http://farm8.staticflickr.com/7414/8720499501_28c6f17c3b_m.jpg"></th>
<td style=text-align: left;"> Realizará as funções de manutenção no Caixa Eletrônico tais como a retirada de envelopes inseridos de depósitos bem como a inserção de valores no Caixa Eletrônico.</td></tr>
</table>

# 4. Visão Geral
Com a finalidade de ilustrar uma visão geral do projeto, é apresentado o diagrama de Caso de Uso do sistema.

![Diagrama](http://farm8.staticflickr.com/7318/8720499457_cca37cf841_b.jpg)

# 5. Gerenciamento de Mudanças de Requisitos
O gerenciamento de mudanças de requisitos trata as seguintes etapas:

* O cliente solicita uma mudança de requisito à fábrica;

* O responsável da fábrica por receber essa mudança sugerida é o Analista de Sistemas;

* O Analista de Sistemas juntamente com o Gerente de Projeto irão analisar tal mudança e avaliar o impacto da mesma no sistema;

* O Gerente do Projeto juntamente com o cliente negociam a mudança pretendida;

* Como resultado dessa negociação ocorrerá ou não a mudança solicitada.

# 6. Documentos Relacionados
Os demais documentos relacionados à documentação, estarão disponíveis em:

[Casos de Uso](https://github.com/Ramyel/EPDS---MACK/wiki/Casos-de-Uso)

[Casos de Teste](https://github.com/Ramyel/EPDS---MACK/wiki/Casos-de-Teste)

[Diagramas de Sequência](https://github.com/Ramyel/EPDS---MACK/wiki/Diagramas-de-Sequ%C3%AAncia)


