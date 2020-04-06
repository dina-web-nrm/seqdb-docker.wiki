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
7. start the services : `make up`



