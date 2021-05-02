## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube

### 10-Instando o Roundcube

RoundCubeMAil, é o cliente de e-mail Web que servira para que possamos administrar nossos emails.
*Primeiro passo iremos criar uma estrutura para facilitar nossa instalação, tendo em vista mkdirque este sera um Servidor Cliente Dedicado.
*Crie uma Pasta chamada **Web** dentro do diretório do usuário e digite no terminal **sudo mkdir web

![Captura de tela_2021-05-02_02-08-55](https://user-images.githubusercontent.com/61568309/116802709-685e9e80-aaeb-11eb-8be9-0251c98747d6.png)

apos criada a pasta web dentro deste caminho e com esta estrutura **/home/usuario/web** vamos baixar o arquivo e realizar os procedimentos de instalação. 

wget https://github.com/roundcube/roundcubemail/releases/download/1.4.11/roundcubemail-1.4.11-complete.tar.gz

![Captura de tela_2021-05-02_02-14-10](https://user-images.githubusercontent.com/61568309/116802783-2b46dc00-aaec-11eb-9712-55bfb7fcf918.png)
tar -xvf roundcubemail-1.4.11-complete.tar.gz
![Captura de tela_2021-05-02_02-16-06](https://user-images.githubusercontent.com/61568309/116802814-7234d180-aaec-11eb-86b9-e2b4c8193ae0.png)

sudo mv roundcubemail-1.4.11 /home/master/web/roundcubemail/

sudo chown -R www-data:www-data /home/master/web/roundcubemail/

sudo chmod 777 -R /home/master/web/roundcubemail/

(Somente nao rodei os últimos arquivos pois meu server estas funcionando)


### A CRIAÇÃO DO BANDO DE DADOS

Iremos Configurar o Banco de Dados para receber algumas informações

No Terminal usuário digite **sudo mysql -u root** isso fara com que entre em modo root ja para altera o MariaDB.

![Captura de tela_2021-05-02_02-23-16](https://user-images.githubusercontent.com/61568309/116803379-6ac1f800-aaed-11eb-9c62-b5144103ba83.png)

Na tela que segue, como mostrado acima insira as informacoes abaixo

Caso precise, mude a senha e usuário do bando de dados no momento da configuração.

PARA CRIAR BANCO DE DADOS INSIRA E DÊ UM ENTER

**CREATE DATABASE roundcube DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;**

PARA CRIAR UM USUARIO INSIRA. OBSERVE QUE VC PRECISARA MUDAR O PASSWORD

**CREATE USER roundcubeuser@localhost IDENTIFIED BY 'password';**

PARA DAR PERMISSAO AO BANCO DE DADOS PARA O USUARIO, INSIRA

GRANT ALL PRIVILEGES ON roundcube.* TO roundcubeuser@localhost;

PARA ATUALIZAR OS PREVILEGIOS DO BANCO USE

**flush privileges;**

PARA SAIR DIGITE

**quit;**

**Agora importe as tabelas para o BANCO DE DADOS, executando o comando:**

**sudo mysql roundcube </home/master/web/roundcubemail/SQL/mysql.initial.sql**

Lembre-se, caso vocẽ use as configurações acima, tome nota:
**Banco de Dados = roundcube**
**Usuário = roundcubeuser@localhost**
**Senha = password**