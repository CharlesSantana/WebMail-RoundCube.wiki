## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
  
### Instalação de Servidor de Email - WebMail-RoundCube

### 13-Configurando o RoundCube

Se tudo deu certo até aqui, você pode entrar no seu email com o usuario e senha de sua maquina.

Acesse como ensinado abaixo par que as telas possam aparecer para vc...

http://seudominio.com/roundcubemail/ ou seuiplocal.com/roundcubemail ou seuippublico.com/roundcubemail

** OBS.: - se não deu certo dê uma olhadinha no arquivo roundcube.conf que foi criado acima, pois tive problemas ao acessar por causa do caminho.**

## Na primeira tela aparecra achecagem dos requisitos que a aplicacao web precisa para rodar, caso alguma dê problema sera necessario instalar o servico.
Importante verifique se o banco de dados ativo.
![Captura de tela_2021-05-02_03-19-09](https://user-images.githubusercontent.com/61568309/116804506-acef3780-aaf5-11eb-9d0c-bffc6009e3ef.png)
![Captura de tela_2021-05-02_03-19-31](https://user-images.githubusercontent.com/61568309/116804518-b8426300-aaf5-11eb-8410-f32846368729.png)

## Nesta segunda tela estará as configuraçoes que irão fazer efeito no site, como nome de exibicao do webservice entre outros...

Mude somente:

Product_Name = com o nome de sua plataforma

Database Setup = com os dados de banco de dados, usuario e senha

Imap Setings = com o servidor de entrada, usuario, senha e porta

Smtp Setings = com o servidor de saida, usuario, senha e porta 

Plugins - Pode marcar todos

![Captura de tela_2021-05-02_03-19-58](https://user-images.githubusercontent.com/61568309/116804531-c6907f00-aaf5-11eb-85ec-c46374363f3e.png)
![Captura de tela_2021-05-02_03-22-09](https://user-images.githubusercontent.com/61568309/116804538-d60fc800-aaf5-11eb-8f1d-7d483d503478.png)
![Captura de tela_2021-05-02_03-24-39](https://user-images.githubusercontent.com/61568309/116804555-f2136980-aaf5-11eb-8528-8e1736373b2e.png)
![Captura de tela_2021-05-02_03-25-14](https://user-images.githubusercontent.com/61568309/116804567-0c4d4780-aaf6-11eb-8b54-33f77ace82b2.png)
![Captura de tela_2021-05-02_03-26-52](https://user-images.githubusercontent.com/61568309/116804609-77971980-aaf6-11eb-83db-48a45ed8d9f2.png)
![Captura de tela_2021-05-02_03-29-21](https://user-images.githubusercontent.com/61568309/116804635-a31a0400-aaf6-11eb-9dc4-2130ccf39f9d.png)
![Captura de tela_2021-05-02_03-30-38](https://user-images.githubusercontent.com/61568309/116804652-c9d83a80-aaf6-11eb-816a-9460d5853ec8.png)

Nesta ultima pagina de configuracao somente para avaliar as configuracoes realizar os testes de envio e recebimento de email, pronto,

![Captura de tela_2021-05-02_03-31-30](https://user-images.githubusercontent.com/61568309/116804662-e96f6300-aaf6-11eb-9918-ae1438f648aa.png)
![Captura de tela_2021-05-02_03-32-13](https://user-images.githubusercontent.com/61568309/116804678-02781400-aaf7-11eb-94ef-a82831d9fe13.png)

Após a instalação é muito importante deletar a pasta **/installer** de dentro do diretório da instalação do e-mail e certificar que a linha
**enable_installer** do arquivo de configuração **config.inc.php** esteja desabilitada, caso você não encontre esta linha de configuração , a instalação ja fez isso para vocẽ.

Para deletar use o comando: **sudo rm /var/www/html/roundcubemail/installer/ -r**

![Captura de tela_2021-05-02_14-57-31](https://user-images.githubusercontent.com/61568309/116822716-d1c7c700-ab56-11eb-9db6-8d7197aea957.png)

Veja as telas de Funcionamento

![Captura de tela_2021-05-02_14-59-44](https://user-images.githubusercontent.com/61568309/116822756-0c316400-ab57-11eb-826a-94752d93436d.png)