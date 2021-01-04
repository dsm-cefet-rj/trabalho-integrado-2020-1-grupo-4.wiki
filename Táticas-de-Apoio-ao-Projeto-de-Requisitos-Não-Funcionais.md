# Táticas de Apoio ao Projeto de Requisitos Não Funcionais
> Táticas baseadas no livro "Software Systems Architecture Working with Stakeholders Using Viewpoints and Perspectives", dos autores Nick Rozanski e Eoin Woods. Foram estudados os capítulos: 24 - The Security Perspective, 25 - The Performance and Scalability Perspective, 26 - The Availability and Resilience Perspective e 28 - Others Perspectives. Na documentação abaixo temos a subseção e sua sugestão de melhoria correspondente. Os ajustes sugeridos são baseados nos problemas encontrados pela equipe de Testes.

## Propostas para a Perspectiva de Segurança:

* ### Ataques por força bruta (Authenticate the Principals):
Princípios da autenticação, utilizando IDs únicos para sessão, usuários e dispositivo/IP. Um mesmo ID não poderia estar em mais de uma sessão ao mesmo tempo.
Exemplo: aplicações que não permitem utilizar várias abas ou vários devices ao mesmo tempo. Como o livro sugeriu, aplicando políticas simples de segurança podemos gerenciar melhor os riscos.

* ### Navegação forçada para rotas autenticadas sem login (Authorize Access):
Algumas páginas podem ser acessadas apenas digitando a URL correspondente, sem necessidade do usuário estar logado/autenticado. Como isso não deveria ocorrer, nossa sugestão é implementar essa autenticação em todas as rotas.

* ### Limitar tempo máximo de sessão válida (Ensure Accountability):
Baseado no feedbacks dos testes de segurança recomendamos um tempo de sessão de 10 a 30 minutos. Isso minimiza as chances de alguma pessoa fazer transações com o nome/ID de outro usuários.

* ### Utilizar ferramentas de terceiros no login (Use Third-Party Security Infrastructure):
Baseado no feedbacks dos testes de segurança, sugerimos que a aplicação utilize ferramentas de terceiros para momentos que envolvam registro ou validação de informações como login com Google, Microsoft, Apple Facebook, etc.

* ### Medir a força da senha a ser cadastrada (Defend in depth):
Além da tática sugerida de utilizar serviços de terceiro confiáveis para acessar o sistema, sugerimos que alguma biblioteca conhecida seja implementada visando medir a força da senha cadastrada. Por segurança, o sistema só deveria aceitar senhas contendo pelo menos uma quantidade mínima de caracteres, letra maiúscula, um número e/ou um caractere especial, por exemplo.
Exemplo de biblioteca: [zxcvbn](https://github.com/dropbox/zxcvbn)

* ### Permitir modificar senha:
Sugerimos que o sistema permita que o usuário modifique a senha. Essa é uma funcionalidade necessária quando temos um sistema que o usuário precisa estar autenticado para acessar o conteúdo. Caso o usuário tenha algum problema com a senha previamente cadastrada, ele deveria ter a possibilidade de alterá-la.


## Propostas para a Perspectiva de Performance:

* ### Limitar sessões ativas por usuário (Reduce Contention via Replication):
Recomendamos limitar acessos que um mesmo usuário pode fazer ao sistema (além do número de devices simultâneos) e suas respectivas funcionalidades, evitando sobrecargas. Poderia, por exemplo, começar limitando a somente 1 sessão e 1 device e aumentar este número se necessário.

* ### Limitar upload de arquivos simultâneos (Minimize Use of Shared Resources):
Recomendamos que seja implementado um limite de upload de arquivo por vez para cada usuário, visando evitar sobrecarga do back-end e inconsistência dos dados. Limitação de uma seção ativa por vez por usuário também colabora nesse ponto.

* ### Limitar tamanho dos arquivos de upload (Minimize Use of Shared Resources):
Devido a limitações de recursos, sugerimos que o tamanho dos arquivos permitidos para upload pelo usuário em Notas tenha um tamanho máximo. Caso o arquivo seja maior que o tamanho estabelecido, poderia ser exibida uma pequena mensagem informando “Tamanho máximo de upload de arquivo: x MB”, por exemplo.

* ### Ajuste contra instabilidade em horários de pico (Reduce Contention via Replication, Minimize Use of Shared Resources):
Considerar replicar o servidor para não sobrecarregar o servidor em horários de pico de uso. 


## Propostas para a Perspectiva de Usabilidade:

* ### Utilizar visuais e estética baseados em Material Design:
Recomendamos o uso de ferramentas de terceiros como o Bootstrap, por exemplo, que garantam a responsividade da tela e Material Design que garanta um glossário de visuais familiar para os usuários.

* ### Tooltips para o usuário receber dicas de interação:

Recomendamos usar tooltips para dar dicas de como o usuário pode interagir, que podem ser implementadas de forma confiável através de ferramentas de terceiros, como por exemplo, a biblioteca [pooper.js](https://popper.js.org/). Uma das principais recomendações do livro é separar a implementação da interface do usuário e a implementação das funcionalidades da aplicação, o que já foi feito neste projeto através da arquitetura em camadas.


## Propostas para a Perspectiva de Confiabilidade:

* ### Log das transações (Log Transactions, Ensure Accountability):
É importante manter um log das transações, caso ocorra algum problema no banco de dados e informação sem backup seja perdida, ou a necessidade de saber se o usuário é responsável por alguma transação. Sugerimos um log, armazenado fora do bando de dados, que registra o tipo de transação e o responsável pela mesma. Assim, problemas no banco de dados não afetam esse log e transações podem ser rastreadas.

* ### Implementar Backup no banco de dados (Identify Backup and Disaster Recovery Solutions):
Caso haja algum problema com o banco de dados, é importante haver um backup disponível. Backups são demorados e costumam afetar a performance do sistema enquanto são feitos. Recomendamos pelo menos um backup por semana, mas o ideal seria um backup por dia. Independente da frequência, recomendados que o backup seja feito num horário de pouco uso do sistema, para que a perda de performance não afete tanto o sistema.

