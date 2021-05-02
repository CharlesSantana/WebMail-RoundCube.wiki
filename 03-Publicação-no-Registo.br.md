## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube

### 03-Publicação no Registo.br

Primeiro passo sera definir o nome do host FQDN ( Fully Qualified Domain Name ) qualificado, que servira para identificar tanto a maquina quanto apontar para as configuracoes do server que sera criado. Basicamente o termo é mudar o nome da maquina

Digite: **sudo hostnamectl set-hostname nomedoserver.com.**

![mudar nome da maquina](https://user-images.githubusercontent.com/61568309/116800087-43126600-aad4-11eb-8e7e-2125aad23cdb.png)

Após mudar o nome da maquina verifique, se realmente foi alterada, digitando **nano /etc/hostname**

![hostname](https://user-images.githubusercontent.com/61568309/116800223-79041a00-aad5-11eb-9ff2-bae822bb7c1d.png)

caso queira pode digitar **hostnamectl** o resultado sera como ha figura abaixo

![Captura de tela_2021-05-01_23-33-37](https://user-images.githubusercontent.com/61568309/116800239-be284c00-aad5-11eb-910e-1698883a3120.png)

Este tutorial utilizará o your_domain durante todo o processo. Você pode comprar um nome de domínio em Registro.br, obter um gratuitamente em https://www.freenom.com/pt/index.html?lang=pt ou usar o registrador de domínios de sua escolha.
Um registro de DNS de tipo A com o your_domain apontando para o endereço IP público do seu servidor. 
