# trabalho-tpi1-git
trabalho de tecnologia para a internet, trabalho N1 calculadora

Este repositório contém um resumo dos principais comandos do Git, com explicações e exemplos práticos de uso, conforme solicitado no trabalho da disciplina.

Principais Comandos do Git
📌 git init

Inicializa um repositório vazio na pasta atual.
Cria a pasta oculta .git, que controla as versões.


📌 git version

Mostra a versão instalada do Git.


📌git clone [https://github.com/usuario/repositorio.git](https://github.com/ofinndetudo/trabalho-tpi1-git)

Baixa (clona) um repositório remoto para sua máquina.
Copia todos os arquivos + histórico de commits.


📌 git pull

Atualiza seu repositório local com as mudanças do repositório remoto.


📌 git add

Envia arquivos para a área de staging, preparando para o commit:

  Adicionar um arquivo:

  git add arquivo.txt


  Adicionar tudo:

  git add .


📌 git commit -m

Cria um registro (snapshot) do estado atual do repositório.


📌git push origin main

Envia os commits locais para o repositório remoto (GitHub).


📌 git checkout

Troca de branch, cria nova branch ou restaura arquivos.

👉 Trocar de branch
git checkout minha-branch

👉 Criar e trocar para a nova branch
git checkout -b nova-branch

👉 Restaurar arquivo modificado
git checkout -- Arquivo.java
