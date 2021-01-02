No Diagrama de Pacotes para a Arquitetura To Be, adicionamos as possíveis pastas responsáveis pelas funções do sistema que não foram implementadas. São elas: Notes, Folders e Form. Essas funcionalidades representam as telas: T05 - Tela de Edições de Notas, T06 - Tela de Leitura de Notas, TC07 - Tela de Templates de Formulários, T08 - Tela de edição de formulários, T09 - Tela de leitura de formulários, T10 - Tela do conteúdo de uma pasta e T11 - Tela de Visualização dos arquivos. O Diagrama de Pacotes e o Diagrama de Comunicação a seguir, e suas descrições, mostram nossas recomendações para essa arquitetura.

# Diagrama de Pacotes do Sistema

![Diagrama de Pacotes do sistema](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Tobe%20Diagrama%20de%20pacotes.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Tobe%20Diagrama%20de%20pacotes.png?raw=true)

Esse diagrama apresenta as pastas e componentes mais importantes do sistema, pois eles compõem as funcionalidades implementadas até o momento e as que ainda serão implementadas. Optamos por manter o estilo MVC por três motivos: ser relativamente simples de se implementar, ser um estilo bem conhecido e ser o estilo usado atualmente, o que evita refatoração. A descrição dos elementos do diagrama está na tabela a seguir:


| Elemento | Descrição  |
|----------|-------|
| Componente App | Componente que inicia a aplicação, chamando o routes |
| Componente routes| Redireciona o usuário para a página inicial da aplicação (Home), ou para a página principal (Dashboard), dependendo se o usuário já está autenticado ou não |
| Pasta front-end/src/containers/Dashboard | Pasta que armazena a página principal da aplicação, onde o usuário pode visualizar suas notas, pastas e formulários |
| Pasta front-end/src/containers/NotFound | Pasta que armazena a página de erro da aplicação, chamada quando se tenta acessar alguma página que não existe |
| Pasta front-end/src/containers/Notes | Pasta que armazena as páginas de visualização e de edição de notas |
| Pasta front-end/src/containers/Folders | Pasta que armazena as páginas de visualização e de edição de pastas |
| Pasta front-end/src/containers/Form | Pasta que armazena as páginas de visualização e de edição de formulários |
| Pasta front-end/src/containers/Home | Pasta onde estão as principais funcionalidades da camada de Vista, como o login e o sign up |
| Componente Home | Componente que representa a página inicial e direciona o usuário para as páginas seguintes |
| Pasta front-end/src/containers/Home/Pages/Welcome | Pasta que armazena o componente Welcome, que complementa o Home, apresentando o nome do app e sua descrição |
| Pasta front-end/src/containers/Home/Pages/Login | Pasta que armazena a página de login, onde o usuário entra com seu email e senha para ter acesso ao app |
| Pasta front-end/src/containers/Home/Pages/Singup | Pasta que armazena a página de Sign Up,  onde o usuário cria uma conta para ter acesso ao app |
| Pasta front-end/src/containers/Home/Pages/ResetPassword | Pasta que armazena a página de resetar a senha, onde a senha do usuário pode ser alterada |
| Pasta front-end/src/components | Pasta onde os componentes usados pelas páginas se encontram, como botões e rotas |
| Pasta back-end/src/models | Pasta que armazena os modelos do sistema, que representam como os objetos são guardados no banco de dados |
| Pasta back-end/src/routes | Pasta que armazena os componentes responsáveis por receber os parâmetros vindos da camada de vista, validá-los e criar os modelos usando esses parâmetros |
| Pasta back-end/src/config | Pasta que guarda algumas configurações do back-end, como o banco de dados e a porta.  Também faz parte da camada de Controle |
| Componentes index | Responsáveis por direcionar a navegação nas pastas|

# Diagramas de Comunicação

Os diagramas a seguir mostram diversos casos de uso envolvendo o foco da nossa aplicação, as notas. Todos os diagramas começam com o usuário logado e na página principal (Dashboard.jsx) e terminam com o resultado do caso de uso sendo salvo no banco de dados.

O intuito desses diagramas é tentar reduzir o uso exagerado do padrão [Facade](https://refactoring.guru/pt-br/design-patterns/facade), removendo alguns componentes index.js, tornando os diagramas (e a arquitetura) mais fáceis de serem entendidos. Note que os componentes da pasta models e os componentes services.js ainda atuam como na arquitetura [As-Is](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/wiki/Arquitetura-As-Is), representando os padrões [DAO](https://www.devmedia.com.br/dao-pattern-persistencia-de-dados-utilizando-o-padrao-dao/30999) e [Mediator](https://refactoring.guru/pt-br/design-patterns/mediator) respectivamente.

## Criar Nova Nota

![To-Be New Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20New%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20New%20Note.png?raw=true)

## Editar uma Nota

![To-Be Edit Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Edit%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Edit%20Note.png?raw=true)

## Excluir Nota

![To-Be Delete Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Delete%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20Delete%20Note.png?raw=true)

## Visualizar Nota

![To-Be View Note](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20View%20Note.png?raw=true)

Para acessar a imagem com mais detalhes, use o [Link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/To-Be%20View%20Note.png?raw=true)