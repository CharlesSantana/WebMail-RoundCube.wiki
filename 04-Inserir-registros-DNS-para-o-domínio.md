## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube

### 04-Inserir registros DNS para o domínio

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