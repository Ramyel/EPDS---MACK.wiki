# Textos do Processo de Release!




### Planejamento - Definição de Release
***
***
Etapa de atribuição de Nova release para o ambiente de Integração!

_PR dos Devs_ -> _Ambiente de Integração_
### Título:
OTRS-XXXXXXXXXXXX: R.1.1 Atribuição de número de release X.YYY.Z

...
Lista dos tickets
...

### Comentário:
R.1.3: Promoção do ticket para integração. 
Aceito no branch “develop”.

***
***
### Encerramento da Integração

_PR de Integração_ -> _Ambiente de Homologaçao (QA)_
### Título:
R.2.4 Integração Encerrada - Release X.YYY.Z

...
Lista dos tickets
...

### Comentário:
R.2.5. Promoção do release para o ambiente de homologação.
Release X.YYY.Z aceito no branch QA.
***
***
### Encerramento da Homologação
_PR de QA_ -> _Branch Master_
### Título:
R.3.4 Homologação encerrada - Release X.YYY.Z

...
Lista dos tickets
...

### Comentário:
R.3.5. Promoção do release X.YYY.Z para PRD.
Aceito no branch "master".
***
***
### Revert de Integração

### Título
Revert "OTRS-XXXXXXXX: Nome do Ticket"

### Comentário:
R.2.3. Revertendo ticket por problemas detectados em teste no ambiente de Integração
Release X.YYY.Z