## Teste de Usabilidade <br>

Para avaliar e testar a usabilidade do software Scratch, foi utilizado as 10 heurísticas de usabilidade para design de interface de usuário desenvolvida pelo Jakob Nielsen:

### Visibilidade do status do sistema (“Visibility of system status”) <br>
Após o cadastro, o sistema poderia informar que o cadastro foi feito com sucesso. Vide a tela de signup <br>
Após a criação da nota, o sistema poderia exibir um alert informando que a nota foi criada com sucesso. <br>
### Combinação entre o sistema e mundo real
O sistema atende à essa heurística pois possui linguagem simples, com a qual acreditamos que qualquer usuário possa se dar bem. Os ícones utilizados refletem um design minimalista, e universal, no sentido de não haver um público alvo específico. Acreditamos que a aplicação "caiba" no modelo mental da maior parte dos usuários que possam utilizá-la. Só se torna um pouco mais difícil para idosos, por estes não lidarem bem com tecnologia geralmente. Pessoas que tem o potencial de "se dar bem" utilizando o aplicativo são justamente aquelas que necessitam anotar, e lembrar de coisas, e querem ter essas anotações consigo por onde forem, inclusive sincronizadas em sua conta de email. 
### Controle e liberdade do usuário (“User control and freedom”) <br>
No caso de o usuário excluir nota, arquivo, ou até mesmo sua conta no app, o app deveria emitir um aviso solicitando a confirmação da ação, e, se possível, até digitação de código enviado por email, ou clicando em algum link de exclusão enviado por email. O que está relacionado ao email serve mais para o caso de exclusão de conta.
### Consistência e Padrões
Após os primeiros usos, o usuário já assimila bem como utilizar. O sistema possui fácil aprendizado, possui design minimalista, cores que lembram o "Post-It", a famosa notinha autoadesiva de _cor amarela_. Na verdade, o tom amarelo também lembra muito o Keep, da Google, que também é um aplicativo de notas. Esse seria um caso de consistência externa. Porém, é necessário mais do que a cor do sistema, ou do ícone. Por exemplo, em relação ao Keep( que pode definir uma expectativa do usuário em relação a outro aplicativo similar que possa utilizar) ainda falta colocar cor nas notas, checklists, lembretes, marcadores.. excluir notas, arquivá-las, alterar layout da aplicação...
### Prevenção de erros (“Error prevention”) <br>
A aplicação poderia alertar o usuário quanto ao tamanho do nome da nota, ou da mensagem, durante a criação da nota.
Durante o cadastro, a aplicação deveria alertar ao usuário de que seu nome não deveria conter números, a não ser que o campo fosse de _username_.
A aplicação poderia cobrar um tamanho mínimo de caracteres para senha e, ainda, cobrar a presença de números e caracteres especiais, no caso da ausência deles. 
### Reconhecimento em vez de recordação (“Recognition rather than recall”) <br> 
Essa heurística dita que o usuário não deve ter que saber informações anteriores de uma outra tela para poder utilizar a tela atual, uma vez que o ser humano tem memória curta. O software atende essa heurística uma vez que cada tela é individualizada para cada função especifica e o software sozinho carrega alguma informação anterior se for necessário. Na figura a seguir possui a evidencia para essa heurística mostrando que ao efetuar um login de usuário automaticamente as notas que esse usuário possui são cadastradas.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Teste%20de%20Usabilidade/Dashboard%20com%20dados.png)
### Flexibilidade e eficiência de uso (“Flexibility and efficiency of use”) <br>
Essa heurística está ligada ao fato do software possuir alguns atalhos de teclado para otimizar a utilização do software, ou até mesmo possuir uma tela de configuração de atalhos. Portanto, o software não atende está heuristica pois não possui nenhum atalho de teclado e nenhuma tela de configuração de atalhos. Na figura a seguir pode ser vista a homepage do **Scratch** e não possui nenhuma tela de configuração de atalhos.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Teste%20de%20Usabilidade/heuristica%207.png)
### Design estético e minimalista (“Aesthetic and minimalist design”) <br>
O software atende a está heurística pois possui um design totalmente clean e com somente informações necessárias ao usuário como segue na imagem de evidencia a seguir onde é mostrada a tela de login de usuário.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Teste%20de%20Usabilidade/login%20de%20usuario.png)
### Ajude os usuários a reconhecer, diagnosticar e se recuperar de erros (“Help users recognize, diagnose, and recover from errors”) <br> 
O software não atende esta heurística, pois na tela de cadastro de usuários quando o usuário preenche de um campo de maneira errada, a interface não possui nenhuma mensagem para indicar ao usuário o erro, a interface simplesmente bloqueia o botão de salvar cadastro para não permitir cadastrar um usuário com dados inválidos. Na figura a seguir pode ser vista a evidencia com uma imagem da tela de cadastro de usuário contendo dados inválidos, porém nenhuma mensagem é mostrada para o usuário corrigir o erro.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Teste%20de%20Usabilidade/heuristica%209.png)
### Ajuda e documentação (“Help and documentation”) <br>
O software não possui nenhuma aba de Ajuda e nenhum manual visando somente ao usuário, as documentações feitas foram todas de documentação de código-fonte. Na figura a seguir e mostrada a homepage do sistema e não possui nenhuma aba de Ajuda. Portanto, não atende essa heurística.
![img](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/blob/main/docs/Teste%20de%20Usabilidade/heuristica%2010.png)
