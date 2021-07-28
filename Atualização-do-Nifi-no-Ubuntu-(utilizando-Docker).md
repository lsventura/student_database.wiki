## Criação e instalação no Docker

### Criação da imagem Ubuntu

Para criação da imagem Ubuntu no Docker é necessário realizar algumas configurações, pois ela precisa estar apta a conectar um container ao localhost + porta. Para isso utilizaremos o codigo abaixo:

    FROM ubuntu:20.04 
    RUN apt-get update && apt-get install -y locales && rm -rf /var/lib/apt/lists/* && localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias
    en_US.UTF-8
    ENV LANG en_US.utf8
    WORKDIR /opt
    EXPOSE 8080
    CMD ["/bin/bash"]

Salvar com o nome dockerfile e colocar em uma pasta especifica.

Abrir o terminal, ir para o diretório onde criou o dockerfile e rodar o seguinte código:
`docker build --tag nifi_ubuntu .`
Onde "nifi_ubuntu" é o nome da imagem que você vai criar.

### Criação do container no Docker
Após criar a imagem, é necessário criar um container, com o código abaixo vamos realizar essa criação:
`docker run -d -p 8080:8080 -v nifi:/opt nifi_ubuntu sleep infinity`

Para entrar no container:
`docker exec -it -u 0 --name container_do_leo nifi_ubuntu /bin/bash`

### Configuração do container
Após entrar no container, é necessário configurar a máquina para que seja compativel rodar o Nifi, para isso execute os comandos abaixo via terminal:

    apt-get update
    apt-get upgrade
    apt-get install software-properties-common
    add-apt-repository ppa:openjdk-r/ppa
    apt-get update
    apt-get install curl
    apt-get install wget
    wget https://archive.apache.org/dist/nifi/1.12.0/nifi-1.12.0-bin.tar.gz
    tar -xvf nifi-1.12.0-bin.tar.gz
    apt-get install openjdk-11-jdk
    export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/
    echo $JAVA_HOME
    apt-get install vim

### Configuração do Nifi
Agora, antes de iniciarmos o Nifi devemos garantir que  as configurações do nifi.properties estejam aderente ao ambiente do Docker, para isso deveremos ir para o caminho /opt/nifi-1.12.0/conf e abrir o arquivo nifi.properties, navegar até a parte "SITE TO SITE PROPERTIES" e deixar as configurações conforme abaixo:

    nifi.remote.input.http.enabled=
    nifi.remote.input.secure=
    nifi.web.http.host=0.0.0.0
    nifi.web.http.port=8080

Salve e depois vá para /opt/nifi-1.12.0/bin e digite o comando `./nifi.sh start` para iniciar o Nifi, navegue ate http://localhost:8080/nifi/ para visualizar o Dataflow.

## Upgrade do Nifi
Agora devemos baixar a última versão da nifi e colocar na pasta raiz que a versão atual do nifi foi instalada:

    cd /opt/
    wget https://archive.apache.org/dist/nifi/1.13.2/nifi-1.13.2-bin.tar.gz
    tar -xvf nifi-1.13.2-bin.tar.gz

Editar o arquivo /opt/nifi-13.2/conf/nifi.properties e alterar as configuraçoes abaixo:

    nifi.remote.input.http.enabled=
    nifi.remote.input.secure=
    nifi.web.http.host=0.0.0.0
    nifi.web.http.port=8080

Copiar os arquivos abaixo da versão anterior para nova versão:

    cp -rf /opt/nifi-1.12.0/flowfile_repository/ /opt/nifi-1.13.2/
    cp -rf /opt/nifi-1.12.0/database_repository/ /opt/nifi-1.13.2/
    cp -rf /opt/nifi-1.12.0/conf/flow.xml.gz /opt/nifi-1.13.2/conf

Verificar se tem alguma diferença entre as versões nos arquivos mencionados no link: https://cwiki.apache.org/confluence/display/NIFI/1.x.0+to+1.x.0+Upgrade



