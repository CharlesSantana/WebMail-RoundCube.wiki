## FACIMP - Faculdade de Imperatriz

**Núcleo de Tecnologia**
[![GitHub last commit](https://img.shields.io/badge/Nucleo-Tecnologia_Facimp-blue?style=&logo=nucleo&link=https://github.com/NT-Facimp/Redes/)](https://github.com/NT-Facimp/Redes)

**Disciplina: Laboratório de Redes - Código Livre**
[![GitHub last commit](https://img.shields.io/badge/Laborátorio-Redes_Código_Livre-blue?style=&logo=debian&link=https://github.com/NT-Facimp/)](https://github.com/NT-Facimp)

**Professor  Paulo Henrique Sousa Barbosa**
[![GitHub last commit](https://img.shields.io/badge/Professor-Paulo_Henrique_PH-blue?style=&logo=Linux&link=https://https://github.com/agenteph/)](https://github.com/agenteph)
 
### Servidor de Email - WebMail - RoundCube - Postfix - Decovet

### 12 Configurando o Apache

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
