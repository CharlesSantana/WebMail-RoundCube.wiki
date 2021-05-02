## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube

### 08-Instalando e Testando Postfix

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


### Testando o Postfix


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

