## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
 
### Servidor de Email - WebMail - RoundCube - Postfix - Decovet

### 01-Conceitos

Para seu entendimento darei alguns conceitos para facilitar a instalação.

O **RoundCube** é um cliente de e-mail IMAP, gratuito que é baseado em uma interface web semelhante a um aplicativo. Oferece muitas funconalidades que todo cliente de email precisa para ser essencial ao uso tanto pessoal quanto empresarial.Seu suporte inclui, catalogo de endereços, gerenciamento de pastas, pesquisa avançada de mensagens, verificação ortográfica e muitas outras surpresas. https://roundcube.net/


**Postfix** - é um agente de transferência de e-mail ( **MTA** ) que é o software responsável pelo encaminhamento e entrega de e-mails (protocolo **SMPT** ), é essencial para criar um servidor de e-mail completo, sendo alternativo ao SENDMAIL.

**MTA ** - sigla em inglês para agente de transferência de mensagens, é o servidor que recebe a mensagem enviada pelo cliente através do protocolo SMTP.

**Decovet** - é um agente servidor dos serviços imap e ṕop3, este é o software responsável pelo envio dos e-mail, permitindo a saída de sua caixa responsável pela saída.

**IMAP** - Internet Message Access Protocol — é um meio de acesso entre o servidor de e-mails e o software cliente. Essa comunicação é feita por meio do protocolo TCP/IP.
Por padrão, o protocolo IMAP utiliza a porta 143 na transferência simples de mensagens ou 993 em conexões criptografadas via SSL. A utilização dessa porta é recomendada para evitar o alto volume de mensagens de spam.

Uma das principais características do protocolo é manter as mensagens no servidor, ou seja, ao acessá-la por meio do software cliente, os e-mails descarregados não são apagados. Além disso, todas as mensagens são controladas por flags. Dessa maneira, há um eficiente controle de status, que permanece o mesmo em todos os dispositivos que acessarem a conta. 
https://www.hscbrasil.com.br/protocolo-imap/#:~:text=Vamos%20partir%20pela%20defini%C3%A7%C3%A3o%3A%20IMAP,mails%20e%20o%20software%20cliente.&text=Uma%20das%20principais%20caracter%C3%ADsticas%20do,mails%20descarregados%20n%C3%A3o%20s%C3%A3o%20apagados.

**SMPT **- O SMTP ou Simple Mail Transfer Protocol, que em português significa Protocolo Simples de Transferência de Correio”, é uma convenção padrão dedicada ao envio de e-mail por meio da internet. A partir de 2013, as operadoras e provedores de internet do Brasil deixaram de usar a 25 e passaram a operar com a 587, com a intenção de diminuir a quantidade de spans.

https://blog.saphir.com.br/smtp-o-que-e-e-como-funciona/#:~:text=O%20SMTP%20ou%20Simple%20Mail,mail%20por%20meio%20da%20internet.



**Sugestão de leitura **- https://blog.remontti.com.br/3744 / https://www.tecmint.com/setup-postfix-mail-server-in-ubuntu-debian/ / 




