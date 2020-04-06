# github, branch ='test'

https://github.com/dina-web-nrm/seqdb-docker/tree/test



* stated in the seqdb -> Version 3.37-SNAPSHOT 
* IMAGE=seqdb:3.38-SNAPSHOT
* IMAGEPUBLIC=seqdb-public-ui:3.35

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

**edit the docker-compose file**
1. if you don't have a database/volume
2. for seqdb -> import-sample-accounts: "true"
3. else -> import-sample-accounts: "false"

**then start the service**

1. start the services : `make up`

**Verify-db**

1. login to the container: seqdb_prod=# docker exec -it shared_db bash
2. login to the database: seqdb_prod=# psql -d seqdb_prod -U postgres
3. seqdb_prod=# \dt seqdb.*
4. seqdb_prod=# \q


**browser**
1. start your browser : http://seqdb-local.dina-web.net 
2. login: 'Admin' /'Admin'
3. verify the  'Specimens' :  should be 0
4. http://seqdb-local.dina-web.net/specimens.html 

##  Configure seqdb

see: https://github.com/CGI-NRM/SeqDB-documentation/wiki/%5BCGI%5D-NRM-Genotype-Import,-testing-the-public-UI
 

### WGS84: load data (change +1  -> Container name = '3000142742')
[from this file, wgs](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/sample-files/cgi/nrm-importer-example-wgs84.xlsx)
1. http://seqdb-local.dina-web.net/specimens.html
2. Should be 96 specimens

```
Position	Tube	Container Name	NRMID	IndividID	Species	Sex	date	Latitude (WGS84)	Longitude (WGS84)	Municipal	County	MU09 - 1	MU09 - 2	MU10 - 1	MU10 - 2	MU05 - 1	MU05 - 2	MU23 - 1	MU23 - 2	MU51 - 1	MU51 - 2	MU59 - 1	MU59 - 2	G10L - 1	G10L- 2	MU50 - 1	MU50 - 2
A01	4025809934	3000142742	NRM-CGI-002610	BI000030	Ursus arctos	Hona	2015-09-23	64,4238	14,4545	Strömsund (S)	Jämtlands län (S)	104	116	151	151	127	127	173	176	142	150	246	248	172	182	130	136
A02	4025809935	3000142742	NRM-CGI-002609	BI000030	Ursus arctos	Hona	2015-08-21	64,4113	14,5071	Strömsund (S)	Jämtlands län (S)	110	120	143	151	125	127	170	172	150	150	246	256	182	182	124	124


``` 
### Verify  seqpublic
http://seqpublic-local.dina-web.net/

- [X] Filter by 'arctos' : http://seqpublic-local.dina-web.net/?filter[species]=arctos 
- [X] 96 Specimens .
- [ ] Filter by arctos && a date-range (date range in the file is 2015-09-01 to 2015-12-31)

- https://seqpublic.nrm.se/?filter[dateFrom]=2015-09-01&filter[dateTo]=2015-12-31&filter[species]=arctos 
- Error when filtering on date : 'Error: request failed with status code 400'



