# History
- updated : 2020-04-06 


# versions
## docker version
Version:      19.03.5, build 633a0ea838

## docker-compose -version
docker-compose version 1.22.0, build f46880fe


***

# Services on this machine

## proxy
* nginx proxy (creates the network : **proxy-docker_default**)

## SeqDB
* seqdb : https://seqdb-beta.dina-web.net/ 
* seqpublic : https://seqpublic-beta.dina-web.net/
* shared_db : common database for seqdb and seqpublic

## Redmine
* redmine_server
* redmine_database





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
