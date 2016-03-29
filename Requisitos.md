## User Stories

**US 01 - Como um possível usuário do sistema, gostaria de efetuar o cadastro como motorista e/ou passageiro.**

Critérios de aceitação:
O sistema deve oferecer as opções de cadastro:
Para motorista:
o cadastro deve solicitar o nome, número de matrícula, número de telefone, e-mail, o número de vagas disponíveis no seu veículo e endereço (bairro e rua).
Para passageiro:
o cadastro deve solicitar o nome, número de matrícula, número de telefone, e-mail e endereço (bairro e rua).

------------------------------------------------------------------------------------------------------------------------

**US 02 - Como um motorista devo cadastrar o meu horário de partida, bem como o horário e o endereço de retorno - caso este endereço seja diferente do cadastrado - para que potenciais passageiros possam visualizar a disponibilidade de vaga.**

Critérios de aceitação:
Ao efetuar a autenticação no sistema, deve ser possível:
cadastrar os meus horários de partida e de retorno para o destino.

------------------------------------------------------------------------------------------------------------------------

**US 03 - Como um motorista gostaria de visualizar as informações do bairro e do horário do passageiro para então poder aceitar ou não a solicitação.**

Critérios de aceitação:
Encontrando pedidos, o sistema deve listar as informações do destino (bairro), horário, nome e foto, para que então seja possível ou não aceitá-los.

-----------------------------------------------------------------------------------------------------------------------

**US 04 - Como um motorista quero aceitar ou recusar um pedido de carona.**

Critérios de aceitação:
Ao ser notificado da solicitação de carona, o motorista deve ter a opção de aceitá-la ou recusá-la.
Ao clicar em “aceitar”, é possível visualizar o telefone do passageiro. O passageiro deve ser notificado. No carro do motorista deve ser subtraído uma vaga do total de vagas disponíveis.
Ao clicar em “recusar” o passageiro deve ser notificado da decisão do motorista.

------------------------------------------------------------------------------------------------------------------------

**US 05 - Como um passageiro devo cadastrar o meu horário de partida, bem como o horário e o endereço de retorno, caso este endereço seja diferente do cadastrado.**

Critérios de aceitação:
Ao efetuar a autenticação no sistema, deve ser possível:
cadastrar os meus horários de partida e de retorno para o destino.

------------------------------------------------------------------------------------------------------------------------

**US 06 - Como um passageiro gostaria de ver quais os motoristas com o mesmo endereço(bairro) e horário de partida que eu.**

Critérios de aceitação:
O sistema deve listar o nome e o número de telefone dos motoristas com as mesmas características informadas pelo passageiro.
O sistema deve listar também aqueles motoristas cuja rota compreendam o meu endereço.
O sistema só deve listar motoristas com pelo menos uma vaga disponível.

------------------------------------------------------------------------------------------------------------------------

**US 07 - Como um passageiro gostaria de ver quais os motoristas com o mesmo endereço(bairro) de destino e horário de retorno que eu.**

Critérios de aceitação:
O sistema deve listar o nome e o número de telefone dos motoristas com as mesmas características informadas pelo passageiro.
O sistema deve listar também aqueles motoristas cuja rota compreendam o meu endereço.
O sistema só deve listar motoristas com pelo menos uma vaga disponível.

------------------------------------------------------------------------------------------------------------------------

**US 08 - Como um passageiro gostaria de agendar uma carona.**

Critérios de aceitação:
O passageiro só pode solicitar carona a um motorista cuja rota compreenda o seu endereço de destino e/ou partida e horários.
O passageiro clica em um dos motoristas listados pelas US 07 e US 08 e tem a opção de solicitar a carona.
O motorista será notificado de que há uma solicitação de carona, com os detalhes de dia e hora.

------------------------------------------------------------------------------------------------------------------------

Novas User Stories (Adicionais)

**US 09 - Como usuário aluno, só posso me cadastrar se tiver um número de matrícula na UFCG válido do sistema, para manter a segurança geral dos pedidos de carona.**

Critérios de aceitação:

O usuário pode ter como login o e-mail, no entanto o cadastro inicial necessita de matrícula
A senha do usuário pode ser cadastrada pelo próprio, ou gerada pelo sistema.
 
---------------------------------------------------------------------------------------------------------------

**US 10- Como administrador, gostaria de ter acesso às operações principais de busca e armazenamento do sistema, para que eu possa depurar caso ocorra qualquer problema.**

Critérios de aceitação:

O sistema deve utilizar um framework de log (Ex: log4J).
As chamadas ao sistema de log deve ser isoladas das regras de negócio do sistema, para facilitar mudanças deste mecanismo.
 
---------------------------------------------------------------------------------------------------------------


**US 11 - Como usuário, minhas requisições de busca não podem levar mais que 0,5s, para que eu possa usar o sistema com dinamicidade.**

Critérios de aceitação:

0,5s é o tempo máximo para a requisição e busca de todas as informações, com a página de resposta carregada.
 
---------------------------------------------------------------------------------------------------------------

