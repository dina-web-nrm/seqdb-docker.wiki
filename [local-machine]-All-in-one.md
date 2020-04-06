# Makefile
 

# seqpublic-local.dina-web.net

## check your proxy and the proxies network

## volumes

this is the volume : db_data_psql

## if you want to start from scratch , remove the database before starting

1. list volumes, check if volume is there
2. `docker volume ls` or `docker volume ls | grep db_data_psql`
3. check the result : `local               seqdb-docker_db_data_psql `
3. erase the volume 
4. `docker volume rm seqdb-docker_db_data_psql `

