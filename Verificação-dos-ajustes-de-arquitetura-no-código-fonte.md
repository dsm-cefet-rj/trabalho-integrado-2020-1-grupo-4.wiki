| Identificador | Status |
|-------|----------|
| 1 | Implementado |
| 2 | Não implementado |
| 3 | Não implementado |
| 4 | Não implementado |
| 5 | Não implementado|
| 6 | Implementado |
| 7 | Parcialmente implementado|
| 8 | Não implementado |
| 9 | Não implementado |
| 10 | Implementado |
| 11 | Implementado |
| 12 | Não implementado |
| 13 | Não implementado |
| 14 | Não implementado |
| 15 | Não implementado|


## #1 [Medir a força da senha a ser cadastrada](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/106)
Status: Implementado

Justificativa: “Resolvido!
[Commit](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/commit/592353a0bb5dfec8050164254157e49cf2146f4a#diff-ecad4670dfaf8a624cfeb354e76d6115db82c6e7454fd8b49e3f13d7cbca8e95)
Agora a senha precisa ter pelo menos 8 caracteres com pelo menos 1 minúsculo, 1 maiúsculo e um número!”

## #2 [Permitir modificar senha](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/104)
Status: Não implementado no projeto até o momento deste documento, há somente um front-end sem funcionalidade real.

Justificativa: “Serviço necessário, porém precisaríamos de um servidor de email SMTP para conseguir fazer isso. Não sei se o oauth resolveria isso, mas o oauth já foi discutido em outra issue.”

## #3 [Remover excesso de arquivos index.js do projeto](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/103)
Status: Não será implementado

Justificativa: “Mudar o padrão de projeto a esse ponto é um trabalho muito grande que exigiria muito tempo para ter certeza que tudo esta funcionando, inviável por questão de tempo mesmo, mas os index para esse padrão são necessários. Difíceis de fazer manutenção? sim, mas um problema que teria que ter sido resolvido no começo do desenvolvimento e não agora.”

## #4 [Implementar Backup no banco de dados](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/102)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Mesmo comentário que a [Issue #99/log das transações](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/99) 
Necessário ver se o Mongo já faz isso e se faz, como.”

## #5 [Limitar sessões ativas por usuário](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/101)
Status: Parcialmente implementado no projeto

Justificativa: “Usamos o [passport-jwt](https://www.npmjs.com/package/passport-jwt) como modo de autenticação no projeto e fazemos isso por meio de token. O token só vai existir ao usuário por 30 min e depois disso expira. 
Eu não sei dizer se esse token é preso ao device ou não (e nem tenho como testar), mas pelo o que conseguir olhar na documentação do passport-jwt, não sei se é possível implementar isso utilizando essa biblioteca.”

## #6 [Limitar upload de arquivos simultâneos](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/100)
Status: Implementado

Justificativa: “Esse limite já existe nas chamadas HTTP entre o front e o back end”

## #7 [Limitar tamanho dos arquivos de upload](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/107)
Status: Parcialmente implementado

Justificativa: “Esse problema envolve vários pontos, vamos lá:
1) O nosso sistema de upload de arquivo é um puro programação orientada a gambiarra, convertemos o arquivo que é mandado ao navegador para base64 e salvamos isso como uma String no banco de dados. Pq fazemos isso? Pq pra fazer um sistema de armazenamento de verdade precisaríamos contratar um serviço de nuvem ( AWS, Azure, etc) para que eles lidassem com o arquivo por parte do back-end.

2) Já existe um limite de aproximadamente 50 mb implementado no back-end

De fato isso não chega ao usuário, vou dar atenção às outras issues e vejo o que faço e atualizo aqui se algo mudar.”

## #8 [Tooltips para o usuário receber dicas de interação](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/98)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Sim, de fato, não há um tutorial ou algo do tipo para que o usuário utilize a aplicação. Seria bom a implementação porém teria que ser levantado um estudo de como esse "tutorial" ou "pop-ups" podem ser implementados no projeto.”

## #9 [Utilizar visuais e estética baseados em Material Design](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/97)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “A aplicação já tem uma estilização própria (que está funcionando) e implementar um material design agora seria trazer várias bibliotecas novas para o projeto além de ter que refazer todo o css e o mockup feito na primeira entrega.”

## #10 [Ajuste contra navegação forçada para rotas sem autenticação de login](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/96)
Status: Implementado 

Justificativa: “Isso já estava na aplicação, na forma de um componente do front-end (src/components/AuthenticatedRoute/), mas o componente tinha um bug que estava olhando pros artefatos errados na memória para saber se o usuário estava logado ou não. [Resolvido](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/commit/2be5024464cb89c5369e781f4f4c6c99c881cb9c#diff-3e69de0e88e9dea00e2f836a29457b54acccfe0716bb2b92d25f34734d6663bb).”

## #11 [Limitar tempo máximo de sessão válida](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/95)
Status: Implementado 

Justificativa: “O token já tinha uma expiração (de 1h), mudei para 30 minutos, [link do commit](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/commit/0803c26c9f8007387159cb599caa955a9ef7d9f1#diff-d240948c7193d1c05362c862d482e9479bfa7c050e10b2756dbc29be8da7f223).”

## #12 [Utilizar ferramentas de terceiros no login](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/94)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Seria o ideal o uso de um Oauth porém o professor não conseguiu chegar nessa matéria e não houve tempo hábil para que conseguíssemos estudar por fora e implementar isso. (A última matéria foi justamente auth mas não houve tempo pra chegar no Oauth)”

## #13 [Ajuste contra ataques por força bruta](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/93)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Como usamos tokens para a autenticação do usuário, não sei exatamente como isso seria implementado no back ou front. Geralmente ataques de força bruta podem ser evitados também pela hospedagem da aplicação. Ponto importante, mas abre um espaço para um estudo muito maior sobre o que fazer em relação a esse tipo de ataque.”

## #14 [Log das Transações](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/99)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Precisaria ser estudado como fazer isso com o Mongo (ver se isso já existe internamente ou se existe alguma ferramenta que faça isso para gente) e ver aonde esses logs ficariam hospedados, algo que provavelmente precisaria de um serviço de hosteamento em nuvem (AWS, Azure, etc).”

## #15 [Ajuste contra instabilidade em horários de pico](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/108)
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Outro problema que toca na área "o que contrataríamos para fazer isso e como iríamos fazer?" em relação a hospedagem e utilização da aplicação. A solução desse problema deve ficar mais clara quando começarmos a ver aonde isso tudo ficaria hospedado e quais as nossas opções para aplicar redundâncias.”
