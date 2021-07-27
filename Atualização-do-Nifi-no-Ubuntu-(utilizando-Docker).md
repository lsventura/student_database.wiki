## Criação da imagem no Docker

Para criação da imagem Ubuntu no Docker é necessário realizar algumas configurações, pois ela precisa estar apta a conectar um container ao localhost + porta. Para isso utilizaremos o codigo abaixo:
`FROM ubuntu:20.04
RUN apt-get update && apt-get install -y locales && rm -rf /var/lib/apt/lists/* \
    && localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
ENV LANG en_US.utf8
WORKDIR /opt
EXPOSE 8080
CMD ["/bin/bash"]`

Salvar com o nome dockerfile e colocar em uma pasta especifica.

Abrir o terminal, ir para o diretório onde criou o dockerfile e rodar o seguinte código:
`docker build --tag nifi_ubuntu .`
Onde nifi_ubuntu é o nome da imagem que você vai criar.

Após criar a imagem, é necessário criar um container, com o código abaixo vamos realizar essa criação:
`docker run -d -p 8080:8080 -v nifi:/opt nifi_ubuntu sleep infinity`

Para entrar no container:
`docker exec -it -u 0 --name container_do_leo nifi_ubuntu /bin/bash`