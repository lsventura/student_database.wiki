## Instalando o Cassandra em um container do Docker

Para começar, abra o terminal:
Primeiramente vamos baixar a imagem: `docker pull cassandra`

Para visualizar as imagens baixadas: `docker images`

Para conseguirmos acesso no cassandra pelo python, devemos informar as configurações de HOST e PORT, pois assim facilita na hora da configuração.
Vamos criar o container, caso abaixo vamos colocar na porta 9042 e no IP 127.0.0.1(localhost):
 - docker run --name cassandra -p 127.0.0.1:9042:9042 -e CASSANDRA_CLUSTER_NAME=MyCluster -e CASSANDRA_ENDPOINT_SNITCH=GossipingPropertyFileSnitch -e CASSANDRA_DC=datacenter1 -d cassandra

Agora vamos entrar no container: `docker exec -it -u 0 cassandra /bin/bash`
Para executar o db do cassandra você deve digitar a seguinte palavra dentro do container: `cqlsh`

## Configurando o Python para ler uma conexão Cassandra

No terminal, instale a lib do drive do cassandra: `pip install cassandra-driver`
Após instalar, você pode optar por baixar o TablePlus - programa que facilita a criação e manipulação de tabelas do Cassandra, além de testar a conexão. - ou, outra opção é criar/manipular tabelas via query no container.

## Criando uma função python para executar uma query dentro do Cassandra
Antes de realizar a consulta é necessário criar uma keyspace e uma tabela no banco do cassandra.
Na função abaixo, basta você alterar para as configurações de Host e IP que configurou no container e no lugar de "keyspace" colocar o nome do keyspace que foi criado.

    from cassandra.cluster import Cluster

    def execute_query(query_text):

    cluster = Cluster(['127.0.0.1'], port=9042)

    session = cluster.connect()

    session.execute('use keyspace; ')

    query = session.execute(query_text)

    cluster.shutdown()

    return query 

Para rodar a função basta colocar a query dentro de uma string e executar a função, após p "result", coloquei a forma de extrair o codigo em json.

    query_text = 'SELECT nome_sinal, valor, id_equipamento, created_at ' \
              'FROM streamsets_line_h ' \
              'WHERE id_equipamento = ' + str(id_equipamento) + ' ' \
              'AND created_at >= ' + str(filter_dat) + ' ALLOW FILTERING ;'
    query = execute_query(query_text)

    result = []
    if query.one() is not None:
    for line in query.current_rows:
        result.append({
                'nome_sinal': line.nome_sinal,
                'valor': line.valor,
                'id_equipamento': line.id_equipamento,
                'created_at': line.created_at
                })
        
    result.sort(key=lambda x: x['created_at'])

Biografia: https://medium.com/swlh/building-a-python-data-pipeline-to-apache-cassandra-on-a-docker-container-fc757fbfafdd