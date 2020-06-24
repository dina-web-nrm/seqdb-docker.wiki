#backup from seqdb_as-machine to biobackup-machine 

notes from 2020-06-24

1. /home/dina/repos/seqdb-docker/bin/backup-to-isit.sh

```
#!/bin/bash
source ../env/.env.postgres
NOW=`date +"%Y-%m-%d"`
TARGET=../db-backup
docker exec shared_db sh -c 'exec  pg_dump -U postgres seqdb_prod' > ${TARGET}/${POSTGRES_DB}_${NOW}.sql
echo $NOW >> biobackup.log
scp ${TARGET}/${POSTGRES_DB}_${NOW}.sql biobackup.nrm.se:/backup/SEQDB &>>biobackup.log
```
## crontab.

root is running the following job<p>
`45 14 * * * cd /home/dina/repos/seqdb-docker/bin && ./backup-to-isit.sh`

