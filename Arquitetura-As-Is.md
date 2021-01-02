Esta página apresenta a arquitetura do projeto até agora. Os diagramas a seguir, e suas descrições, mostram nossa análise da arquitetura As-Is, assim como um exemplo da execução de uma história de usuário:

# Diagrama de Pacotes Visão Geral do Sistema

![Diagrama de Pacotes de Visão geral](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Visao%20Geral%20Diagrama%20de%20pacotes.png?raw=true)

Para acessar a imagem com mais detalhes, use o esse [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Visao%20Geral%20Diagrama%20de%20pacotes.png?raw=true)

Esse diagrama apresenta uma visão de alto nível das pastas do projeto, possibilitando uma visão geral do sistema. Através dele, é possível constatar que o estilo arquitetural utilizado é em Camadas, utilizando o padrão MVC. A pasta “Front-End” configura a Camada de Vista e a pasta “Back-End” configura as Camadas de Controle e de Modelo. A descrição dos elementos representados no diagrama está na tabela a seguir:


| Elemento | Descrição  |
|----------|-------|
|Pasta front-end/src | Pasta que armazena as pastas e componentes que compõem a Camada de Vista |
| Pasta back-end/src/models | Pasta que armazena as pastas e componentes que compõem a Camada de Modelo |
| Pasta back-end/src/routes | Pasta que armazena as pastas e componentes que compõem a camada de Controle |
| Pasta back-end/src/config | Pasta que guarda algumas configurações do back-end, como o banco de dados e a porta. Também faz parte da camada de Controle |
| Componentes index | Responsáveis por direcionar a navegação nas pastas |


# Diagrama de Pacotes As-Is do Sistema

![Diagrama de Pacote AsIs do Sistema](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIs%20-%20Diagrama%20de%20Pacotes%20Sprint%202.png)

Para acessar a imagem com mais detalhes, use o esse [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIs%20-%20Diagrama%20de%20Pacotes%20Sprint%202.png?raw=true)

Esse diagrama apresenta uma visão detalhada das pastas e componentes mais importantes do sistema, ou seja, as funcionalidades implementadas até o momento. 
Como dito anteriormente, identificamos que esse projeto utiliza o padrão MVC. O padrão MVC separa a aplicação em 3 camadas: camada de interação do usuário(view), a camada de manipulação dos dados (model) e camada de controle (controller). 

Nesse projeto, a Camada de Vista possui duas pastas principais: containers e components. A pasta containers é composta pelos elementos: Dashboard, NotFound e Home, que por sua vez possui Login, Signup, ResetPassword e Welcome. Em conjunto, esses elementos representam as telas: T01 - Tela Inicial, T02 - Tela de Cadastro e  T03 - Tela de Login. A Camada de Modelos e a Camada de Controle estão representadas no back-end do projeto. 

| Elemento | Descrição  |
|----------|-------|
| Componente App | Componente que inicia a aplicação, chamando o routes no back-end. |
| Componente routes | Redireciona o usuário para a página inicial da aplicação (Home), ou para a página principal (Dashboard), dependendo se o usuário já está autenticado ou não. | 
| Pasta front-end/src/containers/Home | Pasta onde estão as funcionalidades “Login”, “Reset Password”, “Signup” e “Welcome”  do projeto. |
| Componente Home | Componente que representa a página inicial e direciona o usuário para as páginas seguintes. |
| Pasta front-end/src/containers/Home/Pages/Welcome | Pasta que armazena o componente Welcome, que complementa o Home, apresentando o nome do sistema e sua descrição. |
| Pasta front-end/src/containers/Home/Pages/Login | Pasta que armazena a página de login, onde o usuário entra com seu email e senha para ter acesso ao sistema. |
| Pasta front-end/src/containers/Home/Pages/Singup | Pasta que armazena a página de Sign Up,  onde o usuário cria uma conta para ter acesso ao sistema. |
| Pasta front-end/src/containers/Home/Pages/ResetPassword | Pasta que armazena a página de resetar a senha, onde a senha do usuário pode ser alterada. |
| Pasta front-end/src/components | Pasta onde os componentes usados pelas páginas se encontram, como botões e rotas. São eles: “AppliedRoute”, “AuthenticatedRoute”, “GoBackButton”, “LoaderButton”, “LogOutButton” e “UnauthenticatedRoute”. |
| Pasta back-end/src/models | Pasta que armazena os modelos do sistema, que representam como os objetos são guardados no banco de dados. |
| Pasta back-end/src/routes | Pasta que armazena os componentes responsáveis por receber os parâmetros vindos da Camada de Vista, validá-los e criar os modelos usando esses parâmetros. |
| Pasta back-end/src/config | Pasta que guarda algumas configurações do back-end, como o banco de dados e a porta.  Também faz parte da Camada de Controle.|
| Componentes index | Responsáveis por direcionar a navegação nas pastas. |


# Diagramas de Comunicação

Os diagramas a seguir ilustram os caminhos que o sistema faz quando executa 2 operações importantes, o Login e o Sign Up. Ambas as operações começam quando o usuário inicia a aplicação, mas se diferenciam quando se atinge a tela inicial (Welcome.jsx). Outro detalhe importante que esses diagramas mostram é o grande uso de componentes index.js, que atuam como fachadas para as pastas, indicando o uso do padrão de projeto [Facade](https://refactoring.guru/pt-br/design-patterns/facade).

## Login

![Diagrama de Comunicação Login](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIsLoginFinal.png?raw=true)

Para acessar a imagem com mais detalhes, use o esse [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIsLoginFinal.png?raw=true)

Neste diagrama vemos que o componente services.js atua como uma conexão entre os componentes do front-end e do back-end, indicando que o padrão de projeto [Mediator](https://refactoring.guru/pt-br/design-patterns/mediator) está sendo usado nessa parte do sistema.

## Sign Up

![Diagrama de Comunicação Sign Up](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIsSignUp.png?raw=true)

Para acessar a imagem com mais detalhes, use o esse [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIsSignUp.png?raw=true)

Neste Diagrama vemos que o componente user.js é o único componente responsável por interagir com o banco de dados, indicando o uso do padrão de projeto [DAO (Data Access Object)](https://www.devmedia.com.br/dao-pattern-persistencia-de-dados-utilizando-o-padrao-dao/30999) nos componentes da pasta models.