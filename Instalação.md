## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube
 
<div id="tips">Useful Tips Section</div> <!-- crie um ID para a div ou span -->
Ou com outro link:

<div id="tips">Useful Tips Section</div>
Chamando outro link para a posição da div ou do link anterior:

<a href="#tips">Visit the Useful Tips Section</a> <!-- Utilize esta Id com # no link para ir até este local -->






### Instalação
Neste WIKI instalaremos o Servidor de E-mail, utilizando <a href="https://github.com/CharlesSantana/WebMail-RoundCube/wiki/Conceitos">POSTFIX E DECOVET</a>
Para instalar um server de e-mail precisaremos de algumas especificações...

### Requerimentos básicos

Precisaremos de um domínio valido como **"dominio.com"** poderá então criar um e-mail como **"usuario@dominio.com"**

Uma maquina física ou virtualizada

Tenha sempre em mãos, informacões importantes como: QUAL O MEU IP É PÚPLICO, QUAL O SERÁ DOMÍNIO

Precisaremos Instalar:

Servidor da web Apache, Lighttpd, Nginx, Cherokee ou Hiawatha

PHP versão 5.4.1 ou superior e <8.0

MariaDB, MySQL, PostgreSQL, SQLite, MSSQL ou banco de dados Oracle

Servidor SMTP (POSTIFIX) e servidor IMAP (DECOVET) com suporte IMAP4 rev1

Usaremos o Ubuntu Server Core 20.04 <a href="https://github.com/CharlesSantana/Linux/wiki/01-Instala%C3%A7%C3%A3o-de-Server-Linux-Ubuntu" target="_blank">Clique aqui para apreder a configurar</a>

## OBSERVAÇÃO
**Em noso Case usaremos: PHP 7,2 - MariaDB - Postfix - Decovet - RoundCube ( mais atual )**
**Tenha em mente que você devera definir o nome de seu dominio em sua maquina, e possuir um registro.br para publicação.**

### 01 - Publicacao Registo.br

Primeiro passo sera definir o nome do host FQDN ( Fully Qualified Domain Name ) qualificado, que servira para identificar tanto a maquina quanto apontar para as configuracoes do server que sera criado. Basicamente o termo é mudar o nome da maquina
Digite: **sudo hostnamectl set-hostname nomedoserver.com.**

![mudar nome da maquina](https://user-images.githubusercontent.com/61568309/116800087-43126600-aad4-11eb-8e7e-2125aad23cdb.png)

Após mudar o nome da maquina verifique, se realmente foi alterada, digitando **nano /etc/hostname**

![hostname](https://user-images.githubusercontent.com/61568309/116800223-79041a00-aad5-11eb-9ff2-bae822bb7c1d.png)

caso queira pode digitar **hostnamectl** o resultado sera como ha figura abaixo

![Captura de tela_2021-05-01_23-33-37](https://user-images.githubusercontent.com/61568309/116800239-be284c00-aad5-11eb-910e-1698883a3120.png)

Um nome de domínio totalmente registrado. Este tutorial utilizará o your_domain durante todo o processo. Você pode comprar um nome de domínio em Registro.br, obter um gratuitamente em https://www.freenom.com/pt/index.html?lang=pt ou usar o registrador de domínios de sua escolha.
Um registro de DNS de tipo A com o your_domain apontando para o endereço IP público do seu servidor. 

### 02 - Inserir registros DNS para o domínio.
De posse com o nome que você já definiu vamos inserir alguns dados no **registro.br**
Este passo ORIENTA o MTA (POSTFIX) para entenda que seu computador esteja na internet para processar o envio do email

![Captura de tela_2021-05-01_23-46-23](https://user-images.githubusercontent.com/61568309/116800686-bf5b7800-aad9-11eb-9ef3-969e071f5232.png)

Digite o MX
![Captura de tela_2021-05-01_23-49-36](https://user-images.githubusercontent.com/61568309/116800613-32182380-aad9-11eb-99f2-0247ff9a02e3.png)

Digite o endereco do site
![Captura de tela_2021-05-01_23-50-46](https://user-images.githubusercontent.com/61568309/116800616-393f3180-aad9-11eb-8121-e53089149a12.png)

Crie o SPF - Este serve para criar regras básicas de segurança. Quem envia o seu email, quem reencaminha, se vc recebe ou filtra os emails entrantes, e de pendendo evita a vc entar em listas de Spans..

Entre neste site, Leia e veja como configurar e gerar o seu SPF : https://gemmail.com.br/gerador-de-registros-spf/
![Captura de tela_2021-05-02_00-00-04](https://user-images.githubusercontent.com/61568309/116800657-84594480-aad9-11eb-9c8b-fb8f75a0ca63.png)
Geralmente após uma ou duas horas todos as informações estarão migradas na web para vc pesquisar.

### 04 - Checagem
**Spanhaus** - ver se seu ip esta listado como perigoso - https://check.spamhaus.org/

**SpanRats** - outro verificador de analisa se seu ip esta listado como SPAN - https://www.spamrats.com/removal.php

Cheque as informacoes do seu site aqui, nestes links...

**Mxtoolbox** -Site de Analise e Ferramentas para dominios- https://mxtoolbox.com/SuperTool.aspx?action=mx%3alinuxitz.com.br&run=toolpage

**ipok** -Site de Analise e Ferramentas para dominios- https://ipok.com.br/

**gemmail**-Gerador de Regra SPF para ser inserido no Contexto TXT do Registo.br -  https://gemmail.com.br/gerador-de-registros-spf/

### 04 - Instalação do Apache
Antes de Efetuar a instalação do apache, atualize.
digite: sudo apt update -y
![Captura de tela_2021-05-02_00-17-24](https://user-images.githubusercontent.com/61568309/116800956-f894e780-aadb-11eb-8d92-ac8d25c4c198.png)
digite: sudo apt upgrade -y
![Captura de tela_2021-05-02_00-17-43](https://user-images.githubusercontent.com/61568309/116800959-02b6e600-aadc-11eb-9ead-6db10d068628.png)

Apos a atualização digite:
sudo apt update
sudo apt install apache2 apache2-utils

![Captura de tela_2021-05-02_00-29-16](https://user-images.githubusercontent.com/61568309/116801277-a6a19100-aade-11eb-8526-c90e9ace8821.png)

Pronto Agora vamos para a próxima etapa

### 05 - Instalação do Banco de Dados - MariaDB
sudo apt update
sudo apt install mariadb-server mariadb-client
![Captura de tela_2021-05-02_00-35-51](https://user-images.githubusercontent.com/61568309/116801254-6e9a4e00-aade-11eb-9f11-99d530c1c5cc.png)


### 6 - Instalação do PHP
sudo apt update
sudo apt install apache2 apache2-utils

![Captura de tela_2021-05-02_00-41-03](https://user-images.githubusercontent.com/61568309/116801320-1fa0e880-aadf-11eb-943d-e5c559d2ac87.png)

### 04 - Instalando o postfix
sudo apt update
sudo apt install mailutils

Este pacote ira instalar as o POSTFIX e suas dependencias, bem como automaticamente chamara a configuração. 

![Captura de tela_2021-05-02_00-42-39](https://user-images.githubusercontent.com/61568309/116801335-668ede00-aadf-11eb-8de8-179bd03118ca.png)

Observe que na configuracao do postfiz ira fazr algumas perguntas na tela.

A opção padrão é **Internet Site** Essa é a opção recomendada para este e a maioria de caso de uso. 

Então, pressione TAB e, depois, ENTER. Se você só vir o texto de descrição, pressione TAB para selecionar OK, depois ENTER.

![posrfix](https://user-images.githubusercontent.com/61568309/116801363-a786f280-aadf-11eb-91b9-e59c1d2a3992.png)

Digite o Seu dominio, mesmo que que vc colocou no seu computador quando vc renomeou e registrou o MX no Registro.br

![postfixx](https://user-images.githubusercontent.com/61568309/116801366-b2418780-aadf-11eb-8c46-725a9455a54e.png)

Se ele não aparecer automaticamente ou se precisar reconfigurar, execute o seguinte comando para iniciá-lo:

**sudo dpkg-reconfigure postfix**

Uma vez instalado o postifix, chegou a hora de verificar a versão 

Digite: **postconf mail_version**

![Captura de tela_2021-05-02_01-06-35](https://user-images.githubusercontent.com/61568309/116801718-b58a4280-aae2-11eb-8fee-ee7457c0b24d.png)

e ver o status, digite: **sudo systemctl status postfix**

![Captura de tela_2021-05-02_01-10-02](https://user-images.githubusercontent.com/61568309/116801774-2598c880-aae3-11eb-8102-b9367dd9ff70.png)


### 08- testando o postfix
Você sabia que o nosso servidor ja esta enviando email?
entao iremos testá-lo

Digite : **telnet gmail-smtp-in.l.google.com 25**

aqui iremos testar um Server Smtp disponivel do Google na porta 25 e o resultado resolve a tela abaixo.

![Captura de tela_2021-05-02_01-35-30](https://user-images.githubusercontent.com/61568309/116802121-c9d03e80-aae6-11eb-8163-0bbe9e9982a8.png)

para sair desta tela precione <ESC> e <ENTER> algumas vezes.

Sabemos que ele esta conectanndo agora vamos enviar um email.

**mail**- comando mail seguido do destinatario **charlesassantana@gmail.com** < Tecle Enter >

Cc: Email do destinatario em copia **charles_santana@hotmail.com** <Tecle Enter>

Subject: Assunto do email **meu teste de email enviado** < Tecle Enter >

E para finalizar o envio tecle CTRL+D

![Captura de tela_2021-05-02_01-18-10](https://user-images.githubusercontent.com/61568309/116801881-59c0b900-aae4-11eb-9e16-a9954fa8e04c.png)

Confira em sua caixa de email o resultado.

![Captura de tela_2021-05-02_01-23telnet gmail-smtp-in.l.google.com 25-53](https://user-images.githubusercontent.com/61568309/116801949-1fa3e700-aae5-11eb-87f9-4142034858b1.png)

![Captura de tela_2021-05-02_01-30-16](https://user-images.githubusercontent.com/61568309/116802181-4fec8500-aae7-11eb-8164-6924a3219ec7.png)

### 09 instando o Decovet

sudo apt update

sudo apt install dovecot-imapd dovecot-pop3d

![Captura de tela_2021-05-02_01-43-31](https://user-images.githubusercontent.com/61568309/116802260-e02aca00-aae7-11eb-88f5-30f125e7ea4b.png)

para restartar o serviço digite **sudo systemctl restart dovecot** ou **sudo service dovecot restart**
sudo apt update
![Captura de tela_2021-05-02_01-49-28](https://user-images.githubusercontent.com/61568309/116802411-cb026b00-aae8-11eb-8b73-4603b926c6c7.png)

Veja o Status do DECOVET **sudo service dovecot status**

![Captura de tela_2021-05-02_01-55-00](https://user-images.githubusercontent.com/61568309/116802475-7c090580-aae9-11eb-8ede-a4f0888f1a9f.png)

### 10 instando o Roundcube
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

### 11 Criação do Bando de Dados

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

### 11 Configurando o Apache

Nesta Configuração do apache, iremos deixar para que os sites instalados possam abrir direcionando para a pagina da web em questão.
Digite no terminal **sudo nano /etc/apache2/sites-available/roundcube.conf**

![Captura de tela_2021-05-02_02-48-45](https://user-images.githubusercontent.com/61568309/116803827-fe48f800-aaf0-11eb-89b7-23108e4e1652.png)

isso criara um arquivo roundcube.conf, para que possamos também habilitar como padrão de leitura do apache criando um VirtualHost coexistindo todos os sites com a mesma porta rodando em um mesmo servico.

o comando **sudo nano /etc/apache2/sites-available/roundcube.conf** Criara um documento fazio!
Cole o seguinte script e deite com as informações para que fique parecido com a imagem:
*Lembre-se vc devera alterar o caminho da pasta, pois neste Wiki, nossa pasta esta localizada em /home/master/web/roundcubemail*

<VirtualHost *:80>

  ServerName seudominio.com

  DocumentRoot /var/www/html/roundcubemail/


  ErrorLog ${APACHE_LOG_DIR}/roundcube_error.log

  CustomLog ${APACHE_LOG_DIR}/roundcube_access.log combined


  <Directory />

    Options FollowSymLinks

    AllowOverride All

  </Directory>


  <Directory /var/www/html/roundcubemail/>

    Options FollowSymLinks MultiViews

    AllowOverride All

    Order allow,deny

    allow from all

  </Directory>


</VirtualHost>


Deixe parecido com este

![Captura de tela_2021-05-02_02-50-33](https://user-images.githubusercontent.com/61568309/116803849-34867780-aaf1-11eb-81bb-5db464e8d3e1.png)

Comando para ativar roundcube.conf como um site padrao. digite: **sudo a2ensite roundcube.conf**

![Captura de tela_2021-05-02_02-58-43](https://user-images.githubusercontent.com/61568309/116804222-829c7a80-aaf3-11eb-88a3-4be6047f3269.png)


Reinie o servido do apache com este comando **sudo systemctl reload apache2**

![Captura de tela_2021-05-02_03-03-49](https://user-images.githubusercontent.com/61568309/116804173-13268b00-aaf3-11eb-888a-1e5cdbf53f0e.png)

### 12 configurando o RoundCube

![Captura de tela_2021-05-02_03-19-09](https://user-images.githubusercontent.com/61568309/116804506-acef3780-aaf5-11eb-9d0c-bffc6009e3ef.png)
![Captura de tela_2021-05-02_03-19-31](https://user-images.githubusercontent.com/61568309/116804518-b8426300-aaf5-11eb-8410-f32846368729.png)

![Captura de tela_2021-05-02_03-19-58](https://user-images.githubusercontent.com/61568309/116804531-c6907f00-aaf5-11eb-85ec-c46374363f3e.png)
![Captura de tela_2021-05-02_03-22-09](https://user-images.githubusercontent.com/61568309/116804538-d60fc800-aaf5-11eb-8f1d-7d483d503478.png)
![Captura de tela_2021-05-02_03-24-39](https://user-images.githubusercontent.com/61568309/116804555-f2136980-aaf5-11eb-8528-8e1736373b2e.png)
![Captura de tela_2021-05-02_03-25-14](https://user-images.githubusercontent.com/61568309/116804567-0c4d4780-aaf6-11eb-8b54-33f77ace82b2.png)
![Captura de tela_2021-05-02_03-26-52](https://user-images.githubusercontent.com/61568309/116804609-77971980-aaf6-11eb-83db-48a45ed8d9f2.png)
![Captura de tela_2021-05-02_03-29-21](https://user-images.githubusercontent.com/61568309/116804635-a31a0400-aaf6-11eb-9dc4-2130ccf39f9d.png)
![Captura de tela_2021-05-02_03-30-38](https://user-images.githubusercontent.com/61568309/116804652-c9d83a80-aaf6-11eb-816a-9460d5853ec8.png)
![Captura de tela_2021-05-02_03-31-30](https://user-images.githubusercontent.com/61568309/116804662-e96f6300-aaf6-11eb-9918-ae1438f648aa.png)
![Captura de tela_2021-05-02_03-32-13](https://user-images.githubusercontent.com/61568309/116804678-02781400-aaf7-11eb-94ef-a82831d9fe13.png)

Apos a instalação é muito importante deletar a pasta **/installer** de dentro do diretório da instalacao do email e certificar que a linha
**enable_installer** do arquivo de configuração **config.inc.php** esteja desabilitada, caso você não encontre esta linha de configuração , a instalação ja fez isso para vocẽ.
 Para deletar use o comando: **sudo rm /var/www/html/roundcubemail/installer/ -r**

Se tudo deu certo até aqui, você pode entrar no seu email com o usuario e senha de sua maquina.

http://seudominio.com/roundcubemail/

** OBS.: - se nao deu certp e uma olhadinha no arquivo roundcube.conf que foi criado acima, pois tive problemas ao acessar por causa do caminho.**

![Captura de tela_2021-05-02_14-57-31](https://user-images.githubusercontent.com/61568309/116822716-d1c7c700-ab56-11eb-9db6-8d7197aea957.png)

Veja as telas de Funcionamento

![Captura de tela_2021-05-02_14-59-44](https://user-images.githubusercontent.com/61568309/116822756-0c316400-ab57-11eb-826a-94752d93436d.png)

### 13-Configurando o primeiro usuário e senha

Bom.. Se este computador ficar na rede vc pode criar mais usuarios para que possam enviar emails,

então... Basta criá-los...

**sudo useradd nomedousuario**
**sudo passwd nomedousuario**

![Captura de tela_2021-05-02_15-03-46](https://user-images.githubusercontent.com/61568309/116822866-a72a3e00-ab57-11eb-9e42-75cbfb64b66b.png)

Logo no primeiro acesso pedira algumas informações

![Captura de tela_2021-05-02_15-05-07](https://user-images.githubusercontent.com/61568309/116822896-cf19a180-ab57-11eb-80b0-6e0f800d215c.png)

Termine o Cadastro e pronto deixe o cliente acessar o e-mail pelo Browser de Preferencia.

![Captura de tela_2021-05-02_15-05-56](https://user-images.githubusercontent.com/61568309/116822930-efe1f700-ab57-11eb-881d-3bf667a41108.png)

## Adendo - MONITORAMENTO

Entre no site **https://www.freshworks.com/website-monitoring/** faca um cadastro e monitore o seu servico e seus links

o bom é que vocẽ pode monitora ate 50 links de graça. Viu como é bom!!!

Clique e veja o monitoramento para este serviço.

https://statuspage.freshping.io/52495-linuxitz

![Captura de tela_2021-05-02_15-59-39](https://user-images.githubusercontent.com/61568309/116824211-6cc49f00-ab5f-11eb-8a40-9e80ed07720e.png)

Espero que esteja feliz com seu novo email



<a href="#tips">Visit the Useful Tips Section</a> <!-- Utilize esta Id com # no link para ir até este local -->

