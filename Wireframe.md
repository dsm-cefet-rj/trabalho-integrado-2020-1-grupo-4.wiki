# Sumário
- [Sumário](#sumário)
- [Telas](#telas)
  - [T01 - Tela inicial <a name="inicial"></a>](#t01---tela-inicial-)
  - [T02 - Tela de Cadastro <a name="cadastro"></a>](#t02---tela-de-cadastro-)
  - [T03 - Tela de Login <a name="login"></a>](#t03---tela-de-login-)
  - [T04 - Tela Principal <a name="principal"></a>](#t04---tela-principal-)
  - [T05 - Tela de Edições de Notas <a name="notasW"></a>](#t05---tela-de-edições-de-notas-)
  - [T06 - Tela de Leitura de Notas <a name="notasR"></a>](#t06---tela-de-leitura-de-notas-)
  - [T07 - Tela de Templates de Formulários <a name="formsT"></a>](#t07---tela-de-templates-de-formulários-)
  - [T08 - Tela de Edição de Formulários <a name="formsW"></a>](#t08---tela-de-edição-de-formulários-)
  - [T09 - Tela de Leitura de Formulários <a name="formsR"></a>](#t09---tela-de-leitura-de-formulários-)
  - [T10 - Tela do Conteúdo de uma Pasta <a name="folder"></a>](#t10---tela-do-conteúdo-de-uma-pasta-)
  - [T11 - Tela de Visualização do Arquivos <a name="file"></a>](#t11---tela-de-visualização-do-arquivos-)
# Telas

Caso vejam algum erro aqui na página ou no conteúdo, por favor me avisem que eu (Zirondi) edito.
 

| id_tela | Nome                     |
|---------|--------------------------|
| T01     | [Inicial](#inicial)      |
| T02     | [Cadastro](#cadastro)    |
| T03     | [Login](#login)          |
| T04     | [Principal](#principal)  |
| T05     | [Nota_W](#notasW)        |
| T06     | [Nota_R](#notasR)        |
| T07     | [Form_Template](#formsT) |
| T08     | [Form_W](#formsW)        |
| T09     | [Form_R](#formsR)        |
| T10     | [Folder](#folder)        |
| T11     | [File View](#file)       |

## T01 - Tela inicial <a name="inicial"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/01-Tela_Inicial.png)

| Id       | Tipo  | Tela | Descrição         | Dominio | Valor minimo | Valor máximo | Válido | Inválido | Obrigatorio | Não obrigatorio |
|----------|-------|------|-------------------|---------|--------------|--------------|--------|----------|-------------|-----------------|
| botao_01 | Botão | T01  | Botão de Login    | -       | -            | -            | -      | -        | x           |                 |
| botao_02 | Botão | T01  | Botão de Cadastro | -       | -            | -            | -      | -        | x           |                 |

## T02 - Tela de Cadastro <a name="cadastro"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/02-Tela_Cadastro.png)

| Id       | Tipo                | Tela | Descrição                                             | Dominio | Valor minimo | Valor máximo | Válido                                                                                                                               | Inválido                                                           | Obrigatorio | Não obrigatorio |
|----------|---------------------|------|-------------------------------------------------------|---------|--------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|-------------|-----------------|
| botao_03 | Botão               | T02  | Botão de retorno                                      | -       | -            | -            | -                                                                                                                                    | -                                                                  | x           |                 |
| form_01  | Campo de Formulário | T02  | Campo de Nome                                         | String  | 3 char       | 50 char      | Se houver 3 ou mais caracteres e 50 ou menos                                                                                         | -                                                                  | x           |                 |
| form_02  | Campo de Formulário | T02  | Campo de Email                                        | String  | 10 char      | 128 char     | Expressão Regular : ^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})$ | Não contemplar as expressão regular                                | x           |                 |
| form_03  | Campo de Formulário | T02  | Campo de Confirmação de Email                         | String  | 10 char      | 128 char     | Ser igual ao campo de Email                                                                                                          | Ser diferente ao Campo de Email                                    | x           |                 |
| form_04  | Campo de Formulário | T02  | Campo de Senha                                        | String  | 8 char       | 128 char     | Deve conter Numeros e Letras Maísculas e Minúsculas                                                                                  | Não pode conter caracteres especiais como "_", "@", "!", "-", "#", | x           |                 |
| form_05  | Campo de Formulário | T02  | Campo de Confirmação de Senha                         | String  | 8 char       | 128 char     | Ser igual ao campo da senha                                                                                                          | Ser diferente do Campo da Senha                                    | x           |                 |
| botao_04 | Botão               | T02  | Botão de Confirmação de Cadastro                      | -       | -            | -            | -                                                                                                                                    | -                                                                  | -           | -               |
| botao_05 | Botão               | T02  | Botão para fechar o modal de Confirmação de Cadastro  | -       | -            | -            | -                                                                                                                                    | -                                                                  | x           |                 |


## T03 - Tela de Login <a name="login"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/03-Tela_Login.png)

| Id       | Tipo                | Tela | Descrição                                     | Dominio | Valor minimo | Valor máximo | Válido                                                         | Inválido                                             | Obrigatorio | Não obrigatorio |
|----------|---------------------|------|-----------------------------------------------|---------|--------------|--------------|----------------------------------------------------------------|------------------------------------------------------|-------------|-----------------|
| botao_06 | Botão               | T03  | Botão de retorno                              | -       | -            | -            | -                                                              | -                                                    | -           | -               |
| form_06  | Campo de Formulário | T03  | Campo de Email                                | String  | 10 char      | 128 char     | Ser um Email válido cadastrado no sistema                      | Não ser um email cadastrado no sistema               | x           |                 |
| form_07  | Campo de Formulário | T03  | Campo de Senha                                | String  | 10 char      | 128 char     | Ser a senha de acesso pro Email de login cadastrada no sistema | Não ser a senha do Email informado no campo de Email | x           |                 |
| botao_07 | Botão               | T03  | Botão de Confirmação para entrar na aplicação | -       | -            | -            | -                                                              | -                                                    | -           | -               |

## T04 - Tela Principal <a name="principal"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/04-Tela_Principal.png)

| Id        | Tipo   | Tela | Descrição                              | Dominio | Valor minimo | Valor máximo | Válido | Inválido | Obrigatorio | Não obrigatorio |
|-----------|--------|------|----------------------------------------|---------|--------------|--------------|--------|----------|-------------|-----------------|
| botao_08  | Botão  | T04  | Botão de retorno                       | -       | -            | -            | -      | -        | -           | -               |
| botao_09  | Botão  | T04  | Botão de Criação de uma nova Nota      | -       | -            | -            | -      | -        | -           | -               |
| botao_10  | Botão  | T04  | Botão de Criação de um novo Formulário | -       | -            | -            | -      | -        | -           | -               |
| botao_11  | Botão  | T04  | Botão de Criação de uma nova Pasta     | -       | -            | -            | -      | -        | -           | -               |
| tabela_01 | Tabela | T04  | Tabela dos botões 09, 10, 11           | -       | -            | -            | -      | -        | -           | -               |
| tabela_02 | Tabela | T04  | Tabela com o conteúdo do Usuário (*)   | -       | -            | -            | -      | -        | -           | -               |

## T05 - Tela de Edições de Notas <a name="notasW"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/05-Nota_W.png)

| Id        | Tipo                | Tela | Descrição                  | Dominio | Valor minimo | Valor máximo | Válido                                    | Inválido                                  | Obrigatorio | Não obrigatorio |
|-----------|---------------------|------|----------------------------|---------|--------------|--------------|-------------------------------------------|-------------------------------------------|-------------|-----------------|
| botao_12  | Botão               | T05  | Botão de retorno           | -       | -            | -            | -                                         | -                                         | -           | -               |
| form_08   | Campo de Formulário | T05  | Nome da Nota               | String  | 8 char       | 128 char     | Conteúdo tendo qualquer caractere latin-1 | Ter algum caractere não latin-1 na string | x           |                 |
| form_09   | Campo de Formulário | T05  | Conteúdo da Nota           | String  | 0 char       | 3000 char    | Conteúdo tendo qualquer caractere unicode | Exceder o valor máximo                    |             | x               |
| tabela_03 | Tabela              | T05  | Lista de arquivos Anexados | -       | -            | -            | -                                         | -                                         | -           | -               |
| botao_13  | Botão               | T05  | Botão de Upload de Anexo   | -       | -            | -            | -                                         | -                                         | -           | -               |
| botao_14  | Botão               | T05  | Botão para Cancelar a Nota | -       | -            | -            | -                                         | -                                         | -           | -               |
| botao_15  | Botão               | T05  | Botão para Salvar a Nota   | -       | -            | -            | -                                         | -                                         | -           | -               |

## T06 - Tela de Leitura de Notas <a name="notasR"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/06-Notas_R.png)

| Id        | Tipo   | Tela | Descrição                | Dominio | Valor minimo | Valor máximo | Válido | Inválido | Obrigatorio | Não obrigatorio |
|-----------|--------|------|--------------------------|---------|--------------|--------------|--------|----------|-------------|-----------------|
| botao_16  | Botão  | T06  | Botão de retorno         | -       | -            | -            | -      | -        | -           | -               |
| botao_17  | Botão  | T06  | Botão para edita a Nota  | -       | -            | -            | -      | -        | -           | -               |
| tabela_04 | Tabela | T06  | Tabela de anexos da nota | -       | -            | -            | -      | -        | -           | -               |

## T07 - Tela de Templates de Formulários <a name="formsT"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/07-Forms_Templates.png)

| Id       | Tipo   | Tela | Descrição                          | Dominio | Valor minimo | Valor máximo | Válido | Inválido | Obrigatorio | Não obrigatorio |
|----------|--------|------|------------------------------------|---------|--------------|--------------|--------|----------|-------------|-----------------|
| botao_18 | Botão  | T07  | Botão de retorno                   | -       | -            | -            | -      | -        | -           | -               |
| botao_19 | Botão  | T07  | Botão do modelo de Formulário      | -       | -            | -            | -      | -        | -           | -               |
| botao_20 | Botão  | T07  | Botão do modelo de Formulário      | -       | -            | -            | -      | -        | -           | -               |
| botao_21 | Botão  | T07  | Botão do modelo de Formulário      | -       | -            | -            | -      | -        | -           | -               |
| botao_22 | Botão  | T07  | Botão do modelo de Formulário      | -       | -            | -            | -      | -        | -           | -               |
| botao_23 | Botão  | T07  | Botão do modelo de Formulário      | -       | -            | -            | -      | -        | -           | -               |
| table_05 | Tabela | T07  | Tabela de Templates de Formulários | -       | -            | -            | -      | -        | -           | -               |
## T08 - Tela de Edição de Formulários <a name="formsW"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/08-Forms_W.png)

| Id       | Tipo                | Tela | Descrição                                           |
|----------|---------------------|------|-----------------------------------------------------|
| botao_24 | Botão               | T08  | Botão de retorno                                    |
| botao_25 | Botão               | T08  | Botão de seleção de tipo de Campo do Formulário     |
| form_10  | Campo de Formulário | T08  | Nome do Formulário                                  |
| form_11  | Campo de Formulário | T08  | Título do Campo do Formulário                       |
| form_12  | Campo de Formulário | T08  | Texto do Campo do Formulário                        |
| botao_26 | Botão               | T08  | Botão de seleção de tipo de Campo do Formulário     |
| form_13  | Campo de Formulário | T08  | Título do Campo do Formulário                       |
| form_14  | Campo de Formulário | T08  | Texto do Campo do Formulário                        |
| botao_27 | Botão               | T08  | Botão para a criação de um novo Campo de Formulário |
| botao_28 | Botão               | T08  | Botão para Cancelar a criação de um Formulário      |
| botao_29 | Botão               | T08  | Botão para Salvar o Formulário                      |

## T09 - Tela de Leitura de Formulários <a name="formsR"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/09-Forms_R.png)

| Id       | Tipo  | Tela | Descrição                      |
|----------|-------|------|--------------------------------|
| botao_30 | Botão | T09  | Botão para retorno             |
| botao_31 | Botão | T09  | Botão para editar o Formulário |

## T10 - Tela do Conteúdo de uma Pasta <a name="folder"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/10-Folder.png)

| Id        | Tipo   | Tela | Descrição                   |
|-----------|--------|------|-----------------------------|
| botao_32  | Botão  | T10  | Botão para o retorno        |
| tabela_06 | Tabela | T10  | Tabela de Arquivos da pasta |
| botao_33  | Botão  | T10  | Botão de Upload             |

## T11 - Tela de Visualização do Arquivos <a name="file"></a>

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/front-end/docs/Guia_de_ids/11-File_View.png)

| Id       | Tipo  | Tela | Descrição                    |
|----------|-------|------|------------------------------|
| botao_34 | Botão | T11  | Botão de retorno             |
| botao_35 | Botão | T11  | Botão para Deletar o Arquivo |


