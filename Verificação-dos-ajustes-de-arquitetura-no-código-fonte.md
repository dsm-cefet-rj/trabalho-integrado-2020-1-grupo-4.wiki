## Medir a força da senha a ser cadastrada
Status: Implementado

Justificativa: “Resolvido!
[Commit](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/commit/592353a0bb5dfec8050164254157e49cf2146f4a#diff-ecad4670dfaf8a624cfeb354e76d6115db82c6e7454fd8b49e3f13d7cbca8e95)
Agora a senha precisa ter pelo menos 8 caracteres com pelo menos 1 minúsculo, 1 maiúsculo e um número!”

## Permitir modificar senha
Status: Não implementado no projeto até o momento deste documento, há somente um front-end sem funcionalidade real.

Justificativa: “Serviço necessário, porém precisaríamos de um servidor de email SMTP para conseguir fazer isso. Não sei se o oauth resolveria isso, mas o oauth já foi discutido em outra issue.”

## Remover excesso de arquivos index.js do projeto
Status: Não será implementado

Justificativa: “Mudar o padrão de projeto a esse ponto é um trabalho muito grande que exigiria muito tempo para ter certeza que tudo esta funcionando, inviável por questão de tempo mesmo, mas os index para esse padrão são necessários. Difíceis de fazer manutenção? sim, mas um problema que teria que ter sido resolvido no começo do desenvolvimento e não agora.”

## Implementar Backup no banco de dados
Status: Não implementado no projeto até o momento deste documento.

Justificativa: “Mesmo comentário que a [Issue #99/log das transações](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-4/issues/99) 
Necessário ver se o Mongo já faz isso e se faz, como.”

## Limitar sessões ativas por usuário
Status: Parcialmente implementado no projeto

Justificativa: “Usamos o [passport-jwt](https://www.npmjs.com/package/passport-jwt) como modo de autenticação no projeto e fazemos isso por meio de token. O token só vai existir ao usuário por 30 min e depois disso expira. 
Eu não sei dizer se esse token é preso ao device ou não (e nem tenho como testar), mas pelo o que conseguir olhar na documentação do passport-jwt, não sei se é possível implementar isso utilizando essa biblioteca.”

## Limitar upload de arquivos simultâneos
Status: Implementado

Justificativa: “Esse limite já existe nas chamadas HTTP entre o front e o back end”
