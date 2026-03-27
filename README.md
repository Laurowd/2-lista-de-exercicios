**1. Cadastro de Usuários**
Comandos utilizados para a criação dos usuários com seus respectivos diretórios *home*:
```bash
sudo useradd -m alice
sudo useradd -m bob
sudo useradd -m carlos
sudo useradd -m daniel
sudo useradd -m erica
```

**2. Criação dos Diretórios**
Comando para criar os diretórios solicitados dentro do diretório *home* do usuário logado:
```bash
mkdir ~/producao ~/rh ~/financeiro ~/ti
```

**3. Cadastro de Grupos**
Comandos para a criação dos grupos no sistema:
```bash
sudo groupadd funcionarios
sudo groupadd gerentes
sudo groupadd informatica
```

**4. Adição de Usuários aos Grupos**
Comandos para vincular os usuários aos seus respectivos grupos suplementares:
```bash
# Grupo funcionários: alice, daniel, erica
sudo usermod -aG funcionarios alice
sudo usermod -aG funcionarios daniel
sudo usermod -aG funcionarios erica

# Grupo gerentes: bob, carlos
sudo usermod -aG gerentes bob
sudo usermod -aG gerentes carlos

# Grupo informática: carlos, alice
sudo usermod -aG informatica carlos
sudo usermod -aG informatica alice
```

**5. Alteração de Dono e Grupo dos Diretórios**
Comandos para definir o usuário dono e o grupo dono de cada diretório simultaneamente:
```bash
sudo chown bob:funcionarios ~/producao
sudo chown erica:gerentes ~/rh
sudo chown bob:gerentes ~/financeiro
sudo chown carlos:informatica ~/ti
```

**6. Alteração de Permissões (Modo Octal e Literal)**
Comandos aplicados para ajustar as permissões conforme os requisitos:

*   **producao** (Usuário e outros: somente leitura. Grupo: leitura, escrita e execução):
    *   Modo Octal: `chmod 474 ~/producao`
    *   Modo Literal: `chmod u=r,g=rwx,o=r ~/producao`

*   **rh** (Usuário e outros: sem permissão. Grupo: leitura, escrita e execução):
    *   Modo Octal: `chmod 070 ~/rh`
    *   Modo Literal: `chmod u=,g=rwx,o= ~/rh`

*   **financeiro** (Usuário: somente leitura. Grupo: escrita e execução. Outros: nenhuma):
    *   Modo Octal: `chmod 430 ~/financeiro`
    *   Modo Literal: `chmod u=r,g=wx,o= ~/financeiro`

*   **ti** (Usuário: leitura, escrita e execução. Grupo: leitura. Outros: nenhuma):
    *   Modo Octal: `chmod 740 ~/ti`
    *   Modo Literal: `chmod u=rwx,g=r,o= ~/ti`

---

### 7. Análise de Permissões de Arquivos e Diretórios (Figura 1)

Com base no resultado do comando `ls -l` apresentado na Figura 1, seguem as respostas:

**a) Quais os nomes dos diretórios contidos nessa relação? Qual o nome dos arquivos contidos nesta relação?**
*   **Diretórios:** `pgms`, `teste1`, `teste2` e `Faturamento`. *(Identificados pela letra "d" no início das permissões).*
*   **Arquivos:** `Controle`, `mbox`, `exemplo` e `Linux`. *(Identificados pelo traço "-" no início das permissões).*

**b) Existe algum usuário do mesmo grupo de Rui? Caso positivo, qual?**
*   Sim. O grupo principal do usuário Rui na listagem é o `Contab`. Os usuários **Pedro** e **Tiago** também possuem arquivos/diretórios vinculados a esse mesmo grupo na lista.

**c) Qual o tamanho do arquivo Controle?**
*   O tamanho é de **1565 bytes**.

**d) Quais as permissões de acesso que os usuários do mesmo grupo de João possuem para acessar o arquivo Controle?**
*   Os usuários do grupo de João (`Financ`) possuem permissões de **leitura e gravação** (`rw-`) sobre o arquivo Controle.

**e) Eu sou do grupo do usuário Pedro, que permissões tenho com relação ao arquivo exemplo?**
*   O grupo de Pedro é o `Contab`, que é o mesmo grupo dono do arquivo "exemplo". Portanto, as permissões são de **leitura e execução** (`r-x`).

**f) Diga o comando completo para permitir que os usuários do mesmo grupo de Rui possam ler e gravar, mas não possam executar o arquivo Linux.**
*   Comando: `chmod g=rw Linux`

**g) Qual o código octal para a permissão de acesso do arquivo exemplo.**
*   As permissões atuais (`-rwxr-xr-x`) correspondem ao código octal **755**.

**h) Qual o código literal para a permissão de acesso do arquivo exemplo.**
*   Código literal: `u=rwx,g=rx,o=rx`

**i) Altere o dono do arquivo Linux para Rui.**
*   Comando: `sudo chown Rui Linux`

**j) Altere o grupo do arquivo Linux para Staff.**
*   Comando: `sudo chgrp Staff Linux` *(ou `sudo chown :Staff Linux`)*
