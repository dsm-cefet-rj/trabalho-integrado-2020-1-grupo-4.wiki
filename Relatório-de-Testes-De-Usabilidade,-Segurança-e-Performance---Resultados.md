## Testes de Segurança <br>
O presente relatório visa documentar falhas encontradas no sistema, a fim de se propor soluções para as mesmas e apoiar a equipe de arquitetura no levantamento dos requisitos de segurança.  

|Características da Falha| Problemas encontrados |
|------------------------|-----------------------|
| Nome: Broken Authentication  | Não há implementado o tempo de sessão válida. Por exemplo: Existe alguma forma de detectar inatividade no sistema, a fim de se “saber” se o usuário deixou sua conta aberta? <br> **Evidencias:** <br> https://drive.google.com/uc?id=1O1Fk4sws2tGVuIKFQL8pLhiIagWycJ3e&export=download   |
| Explorabilidade: 3     | A aplicação não possui autenticação multi-fator, e favorece a troca constante de senhas, o que pode facilitar ataques por força bruta. A  equipe poderia implementar autenticação com uso de telefone celular, em caso de o usuário estar acessando uma máquina estranha, assim como empresas tais como Google e Microsoft implementam em seus sistemas de autenticação <br> **Evidencias:** <br> https://drive.google.com/uc?id=1UXaPNXIiN6tektrm5BHiWdOerL86rOQL&export=download|
| Fraqueza de Segurança: <br> Prevalencia:2 <br> Detectabilidade:2 <br> Impacto Técnico: 3 |    O sistema é suscetivel a ataques por força bruta, uma vez que invasores podem possuir listas de login e senha roubados de outros sites. Por isso é recomendado aos usuários nunca utilizarem a mesma senha em todos os sites que utiliza. <br>     Poderia haver implementado um limite de tentativas de login no sistema, a fim de frustrar tentativas de ataque por força bruta.  <br>     (Na verdade, ainda não havia sido implementada a autenticação) <br> **Evidencias:** <br> https://drive.google.com/file/d/1eF3MU0PZCLET-QM1TCBxD5PQ2oryptQG/view?usp=sharing <br> Dados: <br> Primeira tentativa: login errado, ou não existente: grupo4@hahaha.com e senha correta: 1234  <br> Segunda tentativa: login existente: grupo4@teste.com e senha errada: 1235 <br>  |
||O sistema não valida a força da senha no cadastro. Seria muito interessante ter essa funcionalidade. <br> **Evidencias** <br> |



