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


# Diagrama de Comunicação do fluxo Login e Cadastro

![Diagrama de Comunicação Login e Cadastro](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/AsIsLoginFinal.png?raw=true)

Esse diagrama de comunicação apresenta o fluxo do cliente no começo da interação com a aplicação, onde é exigido que ele efetue um login com uma conta já existente ou cadastre uma nova. Quando ele cadastra uma nova conta, ela é enviada para o Banco de Dados. Quando ele efetua o login, as informações inseridas são validadas com as contidas no banco de dados e em seguida ele é direcionado para Tela Inicial, caso o login esteja correto.