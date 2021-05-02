## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube
 
### Instalação
Neste WIKI instalaremos o Servidor de E-mail, utilizando <a href="https://github.com/CharlesSantana/WebMail-RoundCube/wiki/Conceitos">POSTFIX E DECOVET</a>
Para instalar um server de e-mail precisaremos de algumas especificações...

### Requerimentos básicos

Precisaremos de um domínio valido como **"dominio.com"** poderá então criar um e-mail como **"usuario@dominio.com"**

Uma maquina física ou virtualizada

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

### 02 - Inserir registros DNS para o domínio.
De posse com o nome que você já definiu vamos inserir alguns dados no **registro.br**
![Captura de tela_2021-05-01_23-46-23](https://user-images.githubusercontent.com/61568309/116800686-bf5b7800-aad9-11eb-9ef3-969e071f5232.png)

Digite o MX
![Captura de tela_2021-05-01_23-49-36](https://user-images.githubusercontent.com/61568309/116800613-32182380-aad9-11eb-99f2-0247ff9a02e3.png)

Digite o endereco do site
![Captura de tela_2021-05-01_23-50-46](https://user-images.githubusercontent.com/61568309/116800616-393f3180-aad9-11eb-8121-e53089149a12.png)

Crie o SPF - Este server para criar regras basicas de seguranca. Quem envia o seu email, quem reencaminha, se vc recebe ou filtra os emails entrantes.

Entre neste site, Leia e veja como configurar e gerar o seu SPF : https://gemmail.com.br/gerador-de-registros-spf/
![Captura de tela_2021-05-02_00-00-04](https://user-images.githubusercontent.com/61568309/116800657-84594480-aad9-11eb-9c8b-fb8f75a0ca63.png)

https://registro.br/
https://mxtoolbox.com/SuperTool.aspx?action=mx%3alinuxitz.com.br&run=toolpage
https://ipok.com.br/
https://gemmail.com.br/gerador-de-registros-spf/
https://freshping.io
https://statuspage.freshping.io/52495-linuxitz


linuxitz.com.br	MX	10 email.linuxitz.com.br
linuxitz.com.br	TXT	"v=spf1 mx a ip4:189.90.47.183 a:gmail-smtp-in.l.google.com include:google.com ~all"

### 04 - Checagem

### 04 - Instalação do Apache

### 05 - Instalação do Banco de Dados - MariaDB

### 6 - Instalação do PHP

### 04 - Instalando o postfix

### 08- testando o postfix

### 09 instando o decovet

### 10 instando o Rpundcube

### 11 Configurando o Apache

### 12 configurando o RoundCube

### 13-Configurando o primeiro usuário e senha


<a href="http://stackoverflow.com" target="_blank">Go</a>