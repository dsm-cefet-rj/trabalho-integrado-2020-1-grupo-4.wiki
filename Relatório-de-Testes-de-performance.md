## Testes de Performance <br>

A execução dos testes de performance levou em consideração os casos em que o sistema possuía um número limitado e elevado de registros para cada coleção do banco de dados. No caso do Skatch, possui atualmente duas coleções (users e notes), os teste foram de performance foram variando de **0 a 1001 registros** de usuários e de notas. Nas imagens 1 e 2 abaixo evidenciam respectivamente que o banco foi populado com no **mínimo 1000 registros** para a coleção de users e de notas. Para medir a performance do Software, foi utilizado a extensão **LightHouse** do navegador Google Chrome.
<br>
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Evidencia-1000-usuarios-cadastrados.png)
Figura 01: Evidencia de banco de dados com mais de 1000 registros de usuarios.
<br>
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Evidencia-1000-notas-cadastrados.png)
Figura 02: Evidencia de banco de dados com mais de 1000 registros de notas.
<br>

### Testes de Performance - Cadastro de Usuário <br>
Novamente os testes de performance de cadastro de usuário levou-se em consideração a variação de quantidade de registros no banco de dados. Foram realizados dos testes: o primeiro o banco de dados não possuía nenhum usuário cadastrado e o segundo, o banco possuía **mais de 1000 usuários**.
<br>
##### Cadastrando novo usuário com banco de dados sem nenhum registro de usuário <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** cadastrando um usuário com o banco de dados com a coleção de usuários vazia.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Cadastro/usuario/0%20users/evidencia.png)
Figura 03: Evidencia de performance do **Scratch** cadastrando usuário com a coleção de usuários no estado inicial vazio.
<br>
##### Cadastrando novo usuário com banco de dados contendo mais de 1000 registro de usuários <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** cadastrando um usuário com o banco de dados com a coleção de usuários contendo mais de **1000 usuários**.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Cadastro/usuario/1000%20users/evidencia.png)
Figura 04: Evidencia de performance do **Scratch** cadastrando usuário com a coleção de usuários contendo mais de **1000 usuários** registrados.
<br>
#### Conclusões sobre os Testes de performance de Cadastro de Usuários <br>
Ao analisar os resultados dos Testes de performance proveniente do **Lighthouse** foi verificado que a alteração da quantidade de usuários cadastrados **não impacta na performance** do Software **Scratch**.
<br>

### Testes de Performance - Cadastro de Notas <br>
Novamente os testes de performance de cadastro de notas levou-se em consideração a variação de quantidade de registros no banco de dados. Foram realizados dos testes: o primeiro o banco de dados não possuía nenhum notas cadastrado e o segundo, o banco possuía **mais de 1000 usuários**.
<br>
##### Cadastrando nova nota com banco de dados sem nenhum registro de nota <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** cadastrando uma nota com o banco de dados com a coleção de notas vazia.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Cadastro/notas/0%20notas/evidencia.png)
Figura 05: Evidencia de performance do **Scratch** cadastrando nota com a coleção de notas no estado inicial vazio.
<br>
##### Cadastrando nova nota com banco de dados contendo mais de 1000 registro de notas <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** cadastrando uma nota com o banco de dados com a coleção de notas contendo mais de **1000 notas**.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Cadastro/notas/1000%20notas/evidencia.png)
Figura 06: Evidencia de performance do **Scratch** cadastrando nota com a coleção de notas contendo mais de **1000 notas** registradas.
<br>
#### Conclusões sobre os Testes de performance de Cadastro de Notas<br>
Ao analisar os resultados dos Testes de performance proveniente do **Lighthouse** foi verificado que a alteração da quantidade de notas cadastrados **impacta fortemente na performance** do Software **Scratch**.
<br>

### Testes de Performance - Login <br>
Para o teste de login, o Teste de performance identificou 4 cenários que necessitária ser testado: primeiro, banco de dados com somente 1 registro de usuário e nenhuma nota cadastrada; segundo, banco de dados com somente 1 usuário e 1000 notas cadastradas; banco de dados com mais de 1000 registros de usuários e nenhuma nota cadastrada; por fim, banco de dados com mais de 1000 usuários cadastrados e mais de 1000 notas cadastradas.

##### Efetuando login banco de dados com somente 1 registro de usuário e nenhuma nota cadastrada <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** efetuando o login de um usuário com o banco de dados com somente 1 registro de usuário e nenhuma nota cadastrada.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Login/1-user-0-notes/evidencia.png)
Figura 07: Evidencia de performance do **Scratch** efetuando login com o banco de dados com somente 1 registro de usuário e nenhuma nota cadastrada.
<br>
##### Efetuando login banco de dados com somente 1 registro de usuário e mais de 1000 notas cadastradas <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** efetuando o login de um usuário com o banco de dados com somente 1 registro de usuário e mais de 1000 notas cadastradas.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Login/1-user-1000-notes/evidencia.png)
Figura 08: Evidencia de performance do **Scratch** efetuando o login de um usuário com o banco de dados com somente 1 registro de usuário e mais de 1000 notas cadastradas.
<br>
##### Efetuando login banco de dados com mais de 1000 registros de usuários e nenhuma nota cadastrada <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** efetuando o login de um usuário com o banco de dados com mais de 1000 registros de usuários e nenhuma nota cadastrada.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Login/1000-users-0-notes/evidencia.png)
Figura 09: Evidencia de performance do **Scratch** efetuando o login de um usuário com o banco de dados com mais de 1000 registros de usuário e nenhuma nota cadastrada.
<br>
##### Efetuando login banco de dados com mais de 1000 registros de usuários e mais de 1000 notas cadastradas <br>
Na figura a seguir pode ser visualizado a performance do **Scratch** efetuando o login de um usuário com o banco de dados com mais de 1000 registros de usuários e mais de 1000 notas cadastradas.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/evidencias%20de%20falhas%20de%20seguran%C3%A7a%20-%20imagens/Teste%20de%20Performance/Login/1000-users-1000-notes/evidencia.png)
Figura 10: Evidencia de performance do **Scratch** efetuando o login de um usuário com o banco de dados com mais de 1000 registros de usuário e nenhuma nota cadastrada.
<br>
#### Conclusões sobre os Testes de performance de Login <br>
Ao analisar os resultados dos Testes de performance proveniente do **Lighthouse** foi verificado que ao efetuar o login a alteração da quantidade de usuários cadastrados **não impacta diretamente na performance** do Software **Scratch**, todavia a alteração da quantidade de notas cadastrados **impacta fortemente na performance** do Software **Scratch**.
<br>