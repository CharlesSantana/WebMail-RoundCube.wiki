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

### 01 - Publicacao Registo.br



![mudar nome da maquina](https://user-images.githubusercontent.com/61568309/116800087-43126600-aad4-11eb-8e7e-2125aad23cdb.png)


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