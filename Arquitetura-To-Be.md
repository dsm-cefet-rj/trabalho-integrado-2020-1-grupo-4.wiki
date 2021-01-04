Esta página apresenta a Arquitetura To Be do projeto após o feedback do sprint passado. Nos diagramas atuais foram corrigidos os problemas de notação e estão mais detalhados que os anteriores, buscando sugerir algumas mudanças que melhorem a arquitetura do sistema. 

É preciso ressaltar que o escopo do projeto foi reduzido, de forma que as funcionalidades referentes a Pasta e Formulário não serão implementadas. Dessa forma, esses elementos também não foram representados no Diagrama de Componentes To Be.


# Diagrama de Componentes do Sistema

![Diagrama de Componentes do Sistema](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Diagrama%20de%20Componentes%20ToBe.png)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Diagrama%20de%20Componentes%20ToBe.png?raw=true)

No front-end, que representa a Camada de Vista, há duas pastas principais: containers e components. A diferença entre esse diagrama e o diagrama da arquitetura As Is é que agora temos a subpasta correspondente às funcionalidades de Notas. Portanto, a pasta containers tem como subpastas:
* Dashboard;
* NotFound; 
* Home, que por sua vez possui como subpastas: Login, Signup, ResetPassword e Welcome. 
* Note, que por sua vez possui como subpastas: EditNote, NewNote e ViewNote.

A pasta components não tem alterações, sendo composta pelas subpastas:
* AppliedRoute;
* AuthenticatedRoute;
* GoBackButton;
* LoaderButton;
* LogOutButton;
* UnauthenticatedRoute.

No src do back-end, há três pastas principais: models, que representa a Camada de Modelo e as pastas config e routes, que representam a Camada de Controle.

Na arquitetura As Is foi possível constatar que as pastas:

* front-end/src/containers/Dashboard
* front-end/src/containers/Home
* front-end/src/containers/Home/Pages
* front-end/src/containers/NotFound
* back-end/src/routes
* back-end/src/models
* back-end/src/config

contém, cada uma, um arquivo index.js exportando os componentes jsx correspondentes.

Isso poderia configurar o padrão de projetos Façade. Por definição, a intenção do padrão Façade é: "Fornecer uma interface unificada para um conjunto de interfaces em um subsistema. Façade define uma interface de nível mais alto que torna o subsistema mais fácil de ser usado."

Criar Façade onde não é necessário pode ser um problema, pois dificulta a manutenção uma vez que os arquivos index.js precisam ser atualizados cada vez que um novo componente é criado. Por esse motivo, visando melhorar a arquitetura, sugerimos na arquitetura To Be remover os arquivos index.js das páginas citadas (e futuras páginas implementadas), deixando apenas os index.js essenciais de "front-end/src" e "back-end/src".

A descrição dos elementos do Diagrama de Componentes To Be está na tabela a seguir:


| Elemento | Descrição  |
|----------|-------|
| App.js | Componente que inicia a aplicação, chamando o routes |
| routes.js | Redireciona o usuário para a página inicial da aplicação (Home), ou para a página principal (Dashboard), dependendo se o usuário já está autenticado ou não |
| front-end/src/containers/Dashboard | Pasta que armazena a página principal da aplicação, onde o usuário pode visualizar suas notas, pastas e formulários |
| front-end/src/containers/NotFound | Pasta que armazena a página de erro da aplicação, chamada quando se tenta acessar alguma página que não existe |
| front-end/src/containers/Note | Pasta que armazena as páginas de visualização e de edição de notas |
| front-end/src/containers/Home | Pasta onde estão as principais funcionalidades da camada de Vista, como o login e o sign up |
| Home.jsx | Componente que representa a página inicial e direciona o usuário para as páginas seguintes |
| front-end/src/containers/Home/Pages/Welcome | Pasta que armazena o componente Welcome, que complementa o Home, apresentando o nome do app e sua descrição |
| front-end/src/containers/Home/Pages/Login | Pasta que armazena a página de login, onde o usuário entra com seu email e senha para ter acesso ao app |
| front-end/src/containers/Home/Pages/Singup | Pasta que armazena a página de Sign Up,  onde o usuário cria uma conta para ter acesso ao app |
| front-end/src/containers/Home/Pages/ResetPassword | Pasta que armazena a página de resetar a senha, onde a senha do usuário pode ser alterada |
| front-end/src/components | Pasta onde os componentes usados pelas páginas se encontram, como botões e rotas |
| back-end/src/models | Pasta que armazena os modelos do sistema, que representam como os objetos são guardados no banco de dados |
| back-end/src/routes | Pasta que armazena os componentes responsáveis por receber os parâmetros vindos da camada de vista, validá-los e criar os modelos usando esses parâmetros |
| back-end/src/config | Pasta que guarda algumas configurações do back-end, como o banco de dados e a porta.  Também faz parte da camada de Controle |
| Componentes index.js | Responsáveis por direcionar a navegação nas pastas|

# Diagramas de Comunicação

Os diagramas a seguir mostram diversos casos de uso envolvendo o foco da nossa aplicação, as notas. Todos os diagramas começam com o usuário logado e na página principal (Dashboard.jsx) e terminam com o resultado do caso de uso sendo salvo no banco de dados.

O intuito desses diagramas é tentar reduzir o uso exagerado do padrão [Facade](https://refactoring.guru/pt-br/design-patterns/facade), removendo alguns componentes index.js, tornando os diagramas (e a arquitetura) mais fáceis de serem entendidos. Note que os componentes da pasta models e os componentes services.js ainda atuam como na arquitetura [As-Is](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/wiki/Arquitetura-As-Is), representando os padrões [DAO](https://www.devmedia.com.br/dao-pattern-persistencia-de-dados-utilizando-o-padrao-dao/30999) e [Mediator](https://refactoring.guru/pt-br/design-patterns/mediator) respectivamente.

## Criar Nova Nota

Considerando um cliente já logado no sistema, ao visualizar a Tela Principal (Dashboard) ele pode escolher a opção para criar uma nova nota (NewNote). Internamente será percorrido “notes/service.js”, “routes/noteRoutes.js”, “models/note.js” e, por fim, será armazenada no banco de dados.

![To-Be New Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20New%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20New%20Note.png?raw=true)


## Editar uma Nota

Considerando um cliente já logado no sistema, ao visualizar a Tela Principal (Dashboard) ele pode escolher uma nota existente para ser editada (EditNote). Internamente será percorrido “notes/service.js”, “routes/noteRoutes.js”, “models/note.js” e, por fim, será atualizada caso alguma mudança tenha sido feita no banco de dados.

![To-Be Edit Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Edit%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Edit%20Note.png?raw=true)


## Excluir Nota

Considerando um cliente já logado no sistema, ao visualizar a Tela Principal (Dashboard) ele pode escolher uma nota existente para ser excluída (DeleteNote). Internamente será percorrido “notes/service.js”, “routes/noteRoutes.js”, “models/note.js” e, por fim, a nota será removida do banco de dados.


![To-Be Delete Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Delete%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Delete%20Note.png?raw=true)

## Visualizar Nota

Considerando um cliente já logado no sistema, ao visualizar a Tela Principal (Dashboard) ele pode escolher uma nota existente para ler (ViewNote). Internamente será percorrido “notes/service.js”, “routes/noteRoutes.js”, “models/note.js” e, por fim, a nota solicitada será buscada no banco de dados.

![To-Be View Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20View%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20View%20Note.png?raw=true)


