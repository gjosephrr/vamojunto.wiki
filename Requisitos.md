### [User Stories](https://docs.google.com/document/u/1/d/18vhtHn0gUpMXOcyNIEWupj-4tJFZTLaGF4nytXaaHXI/pub)

Novas User Stories (Adicionais)

US 09 - Como usuário aluno, só posso me cadastrar se tiver um número de matrícula na UFCG válido do sistema, para manter a segurança geral dos pedidos de carona.

Critérios de aceitação:

O usuário pode ter como login o e-mail, no entanto o cadastro inicial necessita de matrícula
A senha do usuário pode ser cadastrada pelo próprio, ou gerada pelo sistema.
 
---------------------------------------------------------------------------------------------------------------

US 10- Como administrador, gostaria de ter acesso às operações principais de busca e armazenamento do sistema, para que eu possa depurar caso ocorra qualquer problema.

Critérios de aceitação:

O sistema deve utilizar um framework de log (Ex: log4J).
As chamadas ao sistema de log deve ser isoladas das regras de negócio do sistema, para facilitar mudanças deste mecanismo.
 
---------------------------------------------------------------------------------------------------------------


US 11 - Como usuário, minhas requisições de busca não podem levar mais que 0,5s, para que eu possa usar o sistema com dinamicidade.

Critérios de aceitação:

0,5s é o tempo máximo para a requisição e busca de todas as informações, com a página de resposta carregada.
 
---------------------------------------------------------------------------------------------------------------

