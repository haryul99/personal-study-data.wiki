# Elasticsearch 구성에 대하여

Elasticsearch는 기본값이 제공되어 설정이 필요하지 않으며
또다른 설정을 하고자 할 경우 클러스터 업데이트 설정 API를 사용하여 실행 중인 클러스터에서 대부분의 설정을 변경할 수 있다.

구성파일은 3가지가 있다

jvm.options - Java 힙메모리 및 환경변수 
elasticsearch.yml - Elasticsearch 옵션 
log4j2.properties - 로그 관련 옵션 

그 외에도 Elasticsearch를 처음 실행할 때 -E 커맨드 라인 명령을 통해서도 가능하다.

3-1) jvm.options

Elasticsearch는 Java의 가상머신 위에서 실행이 되는데 7.0 기준으로 1gb의 힙메모리가 기본으로 설정되어 있다. 이 설정들은 jvm.options 파일에서 아래 내용들을 수정하여 변경할 수 있다.

elasticsearch.yml

elasticsearch 실행 환경에 대한 실제 설정들은 대부분 elasticsearch.yml 파일에서 설정한다. 확장자에서 보듯 YAML 문법으로 설정을 하기 때문에 옵션을 설정할 때는 들여쓰기에 유의해야 한다.

cluster.name: "<클러스터명>"

클러스터명을 설정할 수 있다. Elasticsearch의 노드들은 클러스터명이 같으면 같은 클러스터로 묶이고 클러스터명이 다르면 동일한 물리적 장비나 바인딩이 가능한 네트워크상에 있더라도 서로 다른 클러스터로 바인딩이 된다. 디폴트 클러스터명은 "elasticsearch" 이며 충돌을 방지하기 위해 클러스터명은 반드시 고유한 이름으로 설정하도록 한다.

node.name: "<노드명>"

실행중인 각각의 elasticsearch 노드들을 구분할 수 있는 노드의 이름을 설정할 수 있다. 설정하지 않으면 노드명은 7.0 버전 부터는 호스트명, 6.x 이하 버전에서는 프로세스 UUID의 첫 7글자가 노드명으로 설정된다.

http.port: <포트 번호>

Elasticsearch가 클라이언트와 통신하기 위한 http 포트를 설정한다. 디폴트는 9200 이며, 포트가 이미 사용중인 경우 9200 ~ 9299 사이 값을 차례대로 사용한다.



cluster.initial_master_nodes: [ "<노드-1>", "<노드-2>" ]

클러스터가 최초 실행될 때 명시된 노드들을 대상으로 마스터 노드를 선출한다.


