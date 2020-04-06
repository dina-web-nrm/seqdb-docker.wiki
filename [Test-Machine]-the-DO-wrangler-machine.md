# DO
* Digital Ocean Machine
* su to correct 'user' when deploying

# History of this document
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



# SeqDB & Seqpublic

## .env-file
```
IMAGE=seqdb:3.38-SNAPSHOT
IMAGE-PUBLIC=seqdb-public-ui:3.35 
```

## URL:s

1. seqdb-beta.dina-web.net
2. seqpublic-beta.dina-web.net

## docker-compose.yml (all-in-one : seqdb and seqpublic) 

```
version: '3.7'

services:
  database:
   image: postgres:9.6
   container_name: shared_db # remmar 20190912 klockan 16:12
   env_file:
     - ./env/.env.postgres
   ports:
      - 5432:5432
   volumes:
     - ./customization/1-init-schema.sql:/docker-entrypoint-initdb.d/init_schema.sql
     - db_data_psql:/var/lib/postgresql/data     
       #- db_335_psql:/var/lib/postgresql/data     
    
  seqdb:
   image: ${IMAGE}
   container_name: seqdb
   environment:
      VIRTUAL_HOST: seqdb-beta.dina-web.net
      spring.datasource.url: jdbc:postgresql://database/seqdb_prod?currentSchema=seqdb
      spring.datasource.username: seqdb_webapp
      spring.datasource.password: changeme
      spring.liquibase.user: seqdb_migration
      spring.liquibase.password: changeme2
      spring.liquibase.contexts: schema-change, initial-data, data-migration, initial-cnc-data
      spring.jpa.properties.hibernate.dialect: org.hibernate.dialect.PostgreSQL95Dialect
      # true if you want to import sample account, else false
      #import-sample-accounts: "true"
      import-sample-accounts: "false"
  public-ui:
   image: seqdb-public-ui:3.35
   container_name: seqpublic
   environment:
      VIRTUAL_HOST: seqpublic-beta.dina-web.net
      spring.datasource.url: jdbc:postgresql://database/seqdb_prod?currentSchema=seqdb
      spring.datasource.username: seqdb_webapp
      spring.datasource.password: changeme
      spring.liquibase.enabled: "false"
      spring.jpa.properties.hibernate.dialect: org.hibernate.dialect.PostgreSQL95Dialect

volumes:
  db_data_psql: # test and local
 #db_335_psql: -- production

networks:
  default:
    external:
       name: proxy-docker_default

```
