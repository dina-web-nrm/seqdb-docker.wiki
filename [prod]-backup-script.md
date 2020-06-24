#backup from seqdb_as-machine to biobackup-machine 

**notes from 2020-06-24**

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
***



## login to biobackup (for root-user)
1. /root/.ssh

```
root@seqdb-as:~/.ssh# cat config 
Host biobackup
  Hostname 193.10.57.124
  User ingierli
  IdentityFile ~/.ssh/biobackup_rsa
```

## crontab -l for root
```
45 14 * * * cd /home/dina/repos/seqdb-docker/bin && ./backup-to-isit.sh
45 12 * * * cd /home/dina/repos/vegadare-docker/bin && ./backup-to-isit.sh'
```

## result on biobackup should be like

`-rw-r--r-- 1 root     root     6499536 Jun 24 17:34 seqdb_prod_2020-06-24.sql`
