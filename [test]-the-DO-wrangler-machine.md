# versions
## docker version
Version:      17.03.0-ce

## docker-compose -version
docker-compose version 1.11.2, build dfed245

# docker-compose.yml

version: '3.0'

services:
  db:
   image: mysql:5.6
   container_name: shared_seqdb_database
   env_file: 
     - ./env/.env.mysql
   ports:
    - 3306:3306
   volumes:
     - ./db/mysql_datadir:/var/lib/mysql
     - ./db/mysql_autoload:/docker-entrypoint-initdb.d:ro
     - ./db/mysql_conf.d:/etc/mysql/conf.d
   network_mode: bridge
  
  seqdb:
   image: dina/seqdb:v3.28.1b
   container_name: seqdb
   environment:
     - VIRTUAL_HOST=seqdb-beta.dina-web.net
     - VIRTUAL_PORT=8080
   links:
     - db:db
   volumes:
      - ./srv/logs:/opt/tomcat/logs
   network_mode: bridge

#networks:
#  default:
#    external:
#       name: proxy-docker_default
