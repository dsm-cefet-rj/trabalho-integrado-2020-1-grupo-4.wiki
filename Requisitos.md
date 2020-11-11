# Sumário
- [Sumário](#sumário)
- [Introdução](#introdução)
- [Histórias do Usuário](#histórias-do-usuário)
  - [UH01 - Efetuar login válido](#uh01---efetuar-login-válido)
    - [Teste de Aceitação](#teste-de-aceitação)
    - [Tela](#tela)
  - [UH02 - Visualizar formulário](#uh02---visualizar-formulário)
    - [Teste de Aceitação](#teste-de-aceitação-1)
    - [Tela](#tela-1)
  - [UH03 - Visualizar pasta](#uh03---visualizar-pasta)
    - [Teste de Aceitação](#teste-de-aceitação-2)
    - [Tela](#tela-2)
  - [UH04 - Visualizar arquivo](#uh04---visualizar-arquivo)
    - [Teste de Aceitação](#teste-de-aceitação-3)
    - [Tela](#tela-3)
  - [UH05 - Cadastro de usuário](#uh05---cadastro-de-usuário)
    - [Teste de Aceitação](#teste-de-aceitação-4)
    - [Tela](#tela-4)
  - [UH06 - Opção de deslogar](#uh06---opção-de-deslogar)
    - [Teste de Aceitação](#teste-de-aceitação-5)
    - [Tela](#tela-5)
  - [UH07 - Criar nova nota](#uh07---criar-nova-nota)
    - [Teste de Aceitação](#teste-de-aceitação-6)
    - [Tela](#tela-6)
  - [UH08 - Cancelar a criação de uma nova nota](#uh08---cancelar-a-criação-de-uma-nova-nota)
    - [Teste de Aceitação](#teste-de-aceitação-7)
    - [Tela](#tela-7)
  - [UH09 - Editar uma nota existente](#uh09---editar-uma-nota-existente)
    - [Teste de Aceitação](#teste-de-aceitação-8)
    - [Tela](#tela-8)
  - [UH10 - Excluir uma nota](#uh10---excluir-uma-nota)
    - [Teste de Aceitação](#teste-de-aceitação-9)
    - [Tela](#tela-9)
  - [UH11 - Visualizar nota](#uh11---visualizar-nota)
    - [Teste de Aceitação](#teste-de-aceitação-10)
    - [Tela](#tela-10)
  - [UH12 - Criar um formulário (parte 1)](#uh12---criar-um-formulário-parte-1)
    - [Teste de Aceitação](#teste-de-aceitação-11)
    - [Tela](#tela-11)
  - [UH13 - Cancelar a criação de um formulário](#uh13---cancelar-a-criação-de-um-formulário)
    - [Teste de Aceitação](#teste-de-aceitação-12)
    - [Tela](#tela-12)
  - [UH14 - Editar um formulário](#uh14---editar-um-formulário)
    - [Teste de Aceitação](#teste-de-aceitação-13)
    - [Tela](#tela-13)
  - [UH15 - Deletar um formulário](#uh15---deletar-um-formulário)
    - [Teste de Aceitação](#teste-de-aceitação-14)
    - [Tela](#tela-14)
  - [UH16 - Cancelar a edição de um formulário](#uh16---cancelar-a-edição-de-um-formulário)
    - [Teste de Aceitação](#teste-de-aceitação-15)
    - [Tela](#tela-15)
  - [UH17 - Visualizar formulário](#uh17---visualizar-formulário)
    - [Teste de Aceitação](#teste-de-aceitação-16)
    - [Tela](#tela-16)
  - [UH18 - Criar pastas no sistema](#uh18---criar-pastas-no-sistema)
    - [Teste de Aceitação](#teste-de-aceitação-17)
    - [Tela](#tela-17)
  - [UH19 - Realizar upload de arquivos nas notas](#uh19---realizar-upload-de-arquivos-nas-notas)
    - [Teste de Aceitação](#teste-de-aceitação-18)
    - [Tela](#tela-18)
  - [UH20 - Visualizar arquivos em uma pasta](#uh20---visualizar-arquivos-em-uma-pasta)
    - [Teste de Aceitação](#teste-de-aceitação-19)
    - [Tela](#tela-19)
  - [UH21 - Deletar arquivo em uma pasta](#uh21---deletar-arquivo-em-uma-pasta)
    - [Teste de Aceitação](#teste-de-aceitação-20)
    - [Tela](#tela-20)
  - [UH22 - Voltar à tela inicial](#uh22---voltar-à-tela-inicial)
    - [Teste de Aceitação](#teste-de-aceitação-21)
    - [Tela](#tela-21)
  - [UH23 - Confirmar cadastro](#uh23---confirmar-cadastro)
    - [Teste de Aceitação](#teste-de-aceitação-22)
    - [Tela](#tela-22)
  - [UH24 - Cancelar edição de nota](#uh24---cancelar-edição-de-nota)
    - [Teste de Aceitação](#teste-de-aceitação-23)
    - [Tela](#tela-23)
  - [UH25 - Upload de arquivos em uma pasta](#uh25---upload-de-arquivos-em-uma-pasta)
    - [Teste de Aceitação](#teste-de-aceitação-24)
    - [Tela](#tela-24)
  - [UH26 - Criar formulário (Parte 2)](#uh26---criar-formulário-parte-2)
    - [Teste de Aceitação](#teste-de-aceitação-25)
    - [Tela](#tela-25)
- [Matriz CRUD](#matriz-crud)
- [Matriz Perfil](#matriz-perfil)
# Introdução

Essa página tem como objetivo documentar e definir os requisitos do projeto.

# Histórias do Usuário

## UH01 - Efetuar login válido

-  **Como** um usuário do sistema

-  **Eu gostaria de** me autenticar

-  **para** poder usar as funcionalidades do sistema

### Teste de Aceitação

-  **Dado** o usuário esteja na tela de login, e tenha inserido o email e senha corretos

-  **Quando** o usuário clicar no botão “Entrar”

-  **Então** o app deve abrir a tela de “Your Archive”

### Tela

**Antes de efetuar o Login**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Login.PNG" alt="tela">

<hr>

**Depois de efetuar o Login**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_inicial_do_Perfil.PNG" alt="tela">

## UH02 - Visualizar formulário

-  **Como** um usuário do sistema

-  **Eu gostaria de** visualizar meus formulários

-  **para** (não especificado)

### Teste de Aceitação

-  **Dado** que o usuário esteja na tela "Your Archive"

-  **Quando** clicar em um formulário existente

-  **Então** deve ser aberta uma tela contendo o formulário. Essa tela deve ter um botão "Editar" que abra uma tela que permita o usuário editar o formulário

### Tela

**Ao clicar num formulário existente**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Ver_Forms_criados.PNG" alt="tela">

<hr>

**Visualizar Formulário**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Visualizar_form.PNG" alt="tela">

## UH03 - Visualizar pasta

-  **Como** um usuário do sistema

-  **Eu gostaria de** visualizar minhas pastas

-  **para** poder visualizar e gerenciar os arquivos presentes nelas, ou adicionar novos arquivos

### Teste de Aceitação

-  **Dado** que o usuário esteja na tela de "Your Archive"

-  **Quando** clicar em uma pasta

-  **Então** a pasta deve ser aberta. Essa tela deve conter o nome da pasta acompanhado de um ícone e da data de criação; pode conter uma lista de arquivos; e deve possuir um botão de upload de arquivo

### Tela

**Clicar numa pasta**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Visualizar_pastas_criadas.PNG" alt="tela">

<hr>

**Visualizar uma pasta**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Arquivos_na_pasta.PNG" alt="tela">

## UH04 - Visualizar arquivo

-  **Como** um usuário do sistema

-  **Eu gostaria de** visualizar meus arquivos

-  **para** poder acessar em outros dispositivos ou liberar espaço no meu dispositivo

### Teste de Aceitação

-  **Dado** que o usuário tenha entrado numa pasta

-  **Quando** clicar em um arquivo

-  **Então** deve ser aberta uma tela que conterá o nome do arquivo acompanhado de um ícone, e o arquivo em si, seja uma imagem, ou um áudio. Essa tela deverá conter também um botão para deletar esse arquivo

### Tela

**Clicar num arquivo**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Arquivos_na_pasta.PNG" alt="tela">

<hr>

**Visualizar um arquivo**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Visualizar_Deletar_Arq.PNG" alt="tela">

## UH05 - Cadastro de usuário

-  **Como** um usuário do sistema

-  **Eu gostaria de** eu gostaria de​ informar meus dados na tela de cadastro

-  **para** que eu possa realizar o meu cadastro

### Teste de Aceitação

-  **Dado** que um usuário esteja na tela inicial (a que é mostrada assim que o app é aberto)

-  **Quando** clicar em "Sign Up"

-  **Então** deve ser aberta uma tela para cadastro de usuário, que deve conter os campos de Nome, Email, Confirmar Email, Senha, Confirmar senha e um botão "Cadastrar" para efetivar o cadastro

### Tela

**Clicar em "Sign Up"**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_inicial.PNG" alt="tela">

<hr>

**Tela de Cadastro**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_de_cadastro.PNG" alt="tela">

## UH06 - Opção de deslogar

-  **Como** um usuário do sistema

-  **Eu gostaria de** ter a opção de deslogar

-  **para** que eu possa sair da aplicação

### Teste de Aceitação

-  **Dado** que o usuário esteja na tela "Your Archive"

-  **Quando** clicar num botão de "setinha para esquerda" no canto esquerdo superior da tela

-  **Então** a aplicação retornará para a tela de login

### Tela

**Clicar na Setinha**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Sair_da_aplicacao.PNG" alt="tela">

<hr>

**Logout - Retorna à tela inicial**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_inicial.PNG" alt="tela">

## UH07 - Criar nova nota

-  **Como** um usuário do sistema

-  **Eu gostaria de** poder criar uma nova nota

-  **para** que eu possa anotar as coisas que preciso

### Teste de Aceitação

-  **Dado** que um usuário esteja na tela de criar nota

-  **Quando** o usuário definir um nome e um conteúdo para nota obedecendo aos critérios de faixa de tamanho de caracteres

-  **Então** a tela "Your Archive" será aberta, e o usuário poderá ver sua nota recém criada no espaço da lista de notas criadas

### Tela

**Criar nota**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_cria%C3%A7%C3%A3o_de_nota.PNG" alt="tela">

<hr>

**Your Archive**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Ver_lista_notas_criadas.PNG" alt="tela">

## UH08 - Cancelar a criação de uma nova nota

-  **Como** um usuário do sistema

-  **Eu gostaria de** poder, na tela de criar uma nova nota, clicar em cancelar

-  **para** desistir de escrever a nota

### Teste de Aceitação

-  **Dado** que um usuário esteja com uma nota aberta, após ser clicado "new note" em "Your Archive"

-  **Quando** clicar em "Cancelar"

-  **Então** a aplicação retorna para a tela de "Your Archive"

### Tela

**Clica em "Cancelar"**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_cria%C3%A7%C3%A3o_de_nota.PNG" alt="tela">

<hr>

**Retorna à "Your Archive"**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Tela_inicial_do_Perfil.PNG" alt="tela">

## UH09 - Editar uma nota existente

-  **Como** um usuário do sistema

-  **Eu gostaria de** editar uma nota

-  **para** que eu possa realizar alterações desejadas

### Teste de Aceitação

-  **Dado** que o usuário esteja na tela de Editar nota

-  **Quando** o usuário alterar o nome da nota, ou o seu conteúdo, obedecendo aos critérios de tamanho de caracteres; ou seus anexos e clicar em salvar

-  **Então** o usuário poderá ver sua nota editada na lista de notas existentes

### Tela

**Visualizar nota**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Visualizar_nota.PNG" alt="tela">

<hr>

**Editar e salvar nota**

<img src="https://raw.githubusercontent.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/main/front-end/docs/Telas_Teste/Ver_lista_notas_criadas.PNG" alt="tela">

## UH10 - Excluir uma nota

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH11 - Visualizar nota

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH12 - Criar um formulário (parte 1)

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH13 - Cancelar a criação de um formulário

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH14 - Editar um formulário

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH15 - Deletar um formulário

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH16 - Cancelar a edição de um formulário

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH17 - Visualizar formulário

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH18 - Criar pastas no sistema

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH19 - Realizar upload de arquivos nas notas

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH20 - Visualizar arquivos em uma pasta

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH21 - Deletar arquivo em uma pasta

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH22 - Voltar à tela inicial

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH23 - Confirmar cadastro

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH24 - Cancelar edição de nota

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH25 - Upload de arquivos em uma pasta

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

## UH26 - Criar formulário (Parte 2)

-  **Como** um usuário do sistema

-  **Eu gostaria de**

-  **para**

### Teste de Aceitação

-  **Dado**

-  **Quando**

-  **Então**

### Tela

**parte1**

<img src="" alt="tela">

<hr>

**parte2**

<img src="" alt="tela">

# Matriz CRUD

| FUNCIONALIDADE / ENTIDADE    | USUÁRIO | NOTA  | FORMULÁRIO | PASTAS | ARQUIVOS |
| ---------------------------- | :-----: | :---: | :--------: | :----: | :------: |
| Criar nova conta             |         |       |            |        |          |
| Entrar na conta              |         |       |            |        |          |
| Fazer logout da conta        |         |       |            |        |          |
| Recuperar Senha              |         |       |            |        |          |
| Criar nova senha             |         |       |            |        |          |
| Criar nova nota              |         |       |            |        |          |
| Salvar nota                  |         |       |            |        |          |
| Visualizar nota              |         |       |            |        |          |
| Editar nota                  |         |       |            |        |          |
| Deletar nota                 |         |       |            |        |          |
| Criar novo formulário        |         |       |            |        |          |
| Salvar formulário            |         |       |            |        |          |
| Visualizar formulário        |         |       |            |        |          |
| Editar formulário            |         |       |            |        |          |
| Deletar formulário           |         |       |            |        |          |
| Criar nova pasta             |         |       |            |        |          |
| Abrir pasta                  |         |       |            |        |          |
| Visualizar arquivos da pasta |         |       |            |        |          |
| Adicionar arquivos na pasta  |         |       |            |        |          |
| Deletar arquivos da pasta    |         |       |            |        |          |

# Matriz Perfil

| **FUNCIONALIDADE / PERFIL**  | **USUÁRIO** |
| ---------------------------- | :---------: |
| Criar nova conta             |      x      |
| Entrar na conta              |      x      |
| Fazer logout da conta        |      x      |
| Recuperar Senha              |      x      |
| Criar nova senha             |      x      |
| Criar nova nota              |      x      |
| Salvar nota                  |      X      |
| Visualizar nota              |      x      |
| Editar nota                  |      x      |
| Deletar nota                 |      x      |
| Criar novo formulário        |      x      |
| Salvar formulário            |      x      |
| Visualizar formulário        |      x      |
| Editar formulário            |      x      |
| Deletar formulário           |      x      |
| Criar nova pasta             |      x      |
| Abrir pasta                  |      x      |
| Visualizar arquivos da pasta |      x      |
| Adicionar arquivos na pasta  |      x      |
| Deletar arquivos da pasta    |      x      |