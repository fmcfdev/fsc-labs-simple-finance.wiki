![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/seu-usuario/seu-repositorio)

1. Faça um fork do repositório acessando [fsc-labs-simple-finance](https://github.com/fmcfdev/fsc-labs-simple-finance) para a branch main do seu repositório
2. No seu terminal, certifique que esteja na branch main: `git switch main` ou `git checkout main`
3. Faça um clone do projeto que fez o fork e que agora está na branch main do seu repositorio

4. Crie uma nova branch para suas alterações: `git checkout -b nova-branch`
5. Implemente as alterações necessárias no projeto

6. Adicione suas alterações: `git add .` para todas as alterações, ou `git add nome-do-arquivo` para o(s) arquivo(s) específico(s)
7. Faça um commit de suas alterações: `git commit -m "breve descrição das alterações"`

8. Faça um push para o seu repositório: `git push origin nova-branch`
9. Antes de abrir uma Pull Request (PR), certifique que sua branch nova-branch esteja atualizada com a branch main do repositório original (upstream) conforme passos abaixo:

  9.1. No github, acesse o repositório original(upstream)

  9.2. Certifique que esteja na branch main do repositorio

  9.3. Copie a url de clone do repositório

  9.4. Volte ao seu terminal git bash

  9.5. Certifique que esteja na branch correta, no nosso exemplo, nova-branch

  9.6. Para acessar a branch main do reopsitório original, digite: `git remote add upstream url-do-repositório-original`

  9.7. Para atualiza o repositório da sua branch ativa com o repositório original, digite: `git fetch upstream`

10. Com tudo atualizado, se necessário, repita os passos 7, 8 e 9.
11. Cria uma PR com uma descrição clara do que foi feito
12. Aguarde aprovação da PR.