# Táticas de Apoio ao Projeto de Requisitos Não Funcionais
> Táticas baseadas no livro "Software Systems Architecture Working with Stakeholders Using Viewpoints and Perspectives", capítulos 24, 25, 26 e 28.

## Propostas para Segurança:

### Utilizar ferramentas de terceiros.
* Autenticação com conta do Google, Facebook, Microsoft, Apple, etc. (Use Third-Party Security Infrastructure)

### Tempo de sessão válida
* Recomendamos um tempo de sessão de 10 a 30 minutos. Isso minimiza as chances de alguma pessoa fazer transações com o nome/ID de outro usuários. (Ensure Accountability)


### Ataques por força bruta
* Princípios da autenticação, utilizando ids únicos para sessão, usuários e dispositivo/IP. Um mesmo id não poderia estar em mais de uma sessão ao mesmo tempo. Exemplo: aplicações  que não permitem utilizar várias abas ou vários devices ao mesmo tempo. Como o livro sugeriu, aplicando políticas simples de segurança podemos gerenciar melhor os riscos. (Authenticate the Principals)

### Força da senha no cadastro
* Permitir modificar senha. (Defend in depth)
* Implementar alguma biblioteca conhecida para medir a força da senha cadastrada, como [zxcvbn.js](https://github.com/dropbox/zxcvbn) ou seguir a tática de login por serviços de terceiros confiáveis que já façam isso. (Use Third-Party Security Infrastructure)


### Navegação forçada para rotas autenticadas sem login
* Implementar autenticação de login em todas as rotas. (Authorize Access)



## Propostas para Performance:

### Limitar sessões (abas e devices)
* Limitar acessos que um mesmo usuário pode fazer ao sistema e suas respectivas funcionalidades, evitando sobrecargas. (Reduce Contention via Replication)

### Limitação de upload de arquivos simultâneos
* Evitar sobrecarga do back-end e inconsistência dos dados. (Minimize Use of Shared Resources)

### Limitação tamanho dos arquivos de upload
* Recomendação da equipe de Arquitetura devido a limitações de recursos e tempo para o projeto.

### Instabilidade em horários de pico
* Considerar replicar o servidor para não sobrecarregar o servidor em horários de pico de uso. (Reduce Contention via Replication, Minimize Use of Shared Resources)


## Propostas para Usabilidade:
* Não há interface pronta porém recomendamos o uso de ferramentas de terceiros como Bootstrap, que garantam a responsividade da tela e Material Design que garanta um glossário de visuais familiar para os usuários.
* Usar tooltips para dar dicas de como o usuário pode interagir, que podem ser implementadas de forma confiável através de ferramentas de terceiros como a biblioteca popper.js (https://popper.js.org/)
> A principal recomendação do livro é separar a implementação da interface do usuário e a implementação das funcionalidades da aplicação, o que já é feito neste projeto através da arquitetura em camadas do MVC.


## Propostas para Confiabilidade:
* Manter um Log das transações separado do banco de dados, não só para recuperação de dados caso haja algum problema no banco, mas para registrar as transações dos usuários e melhorar a Accountability. (Log Transactions, Ensure Accountability)
* Fazer Backup do banco com frequência, de preferência em horários de pouco uso da aplicação. (Identify Backup and Disaster Recovery Solutions)
