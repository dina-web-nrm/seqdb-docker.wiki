# Makefile
 

# docker-compose.local.yml

## check your proxy and the proxies network
see the end of the docker-compose.local.yml-file

```
networks:
  default:
    external:
       name: <name-of-the-network>
``` 

## volumes

this is the volume : db_data_psql

## if you want to start from scratch,rm the volume before starting

1. list volumes, check if volume is there
2. `docker volume ls` or `docker volume ls | grep db_data_psql`
3. check the result : `local               seqdb-docker_db_data_psql `
4. stop the services : `docker-compose -f docker-compose.local.yml down`
5. erase the volume 
6. `docker volume rm seqdb-docker_db_data_psql `


## start and verify database

**edit the docker-compose file **
1. for seqdb -> import-sample-accounts: "true"

**then start the service**

1. start the services : `make up`

**Verify-db**

3. login to the container: seqdb_prod=# docker exec -it shared_db bash
4. login to the database: seqdb_prod=# psql -d seqdb_prod -U postgres
5. seqdb_prod=# \dt seqdb.*
6. seqdb_prod=# \q


**browser**
1. start your browser : http://seqdb-local.dina-web.net 
2. login: 'Admin' /'Admin'
3. verify the  'Specimens' :  should be 0
4. http://seqdb-local.dina-web.net/specimens.html 

##  Configure seqdb

see: https://github.com/CGI-NRM/SeqDB-documentation/wiki/%5BCGI%5D-NRM-Genotype-Import,-testing-the-public-UI
 

### Felaktiga-koordinater : load data (Container name = '3000142742') 
[from this file](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/sample-files/cgi/nrm-importer-example.xlsx)
1. http://seqdb-local.dina-web.net/specimens.html
2. Should be 96 specimens

### WGS84: load data (change +1  -> Container name = '3000142742')
[from this file, wgs](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/sample-files/cgi/nrm-importer-example-wgs84.xlsx)
1. http://seqdb-local.dina-web.net/specimens.html
2. Should be 96 specimens

### Verify  seqpublic
http://seqpublic-local.dina-web.net/


- [] Filter by arctos
- [] Filter by arctos && a date-range
