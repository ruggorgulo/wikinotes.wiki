### Gui client

```
sudo apt-get install pgadmin3
```


### Postgres docker image

##### Where to Store Data

* Let Docker manage the storage of your database data using its own internal volume management.
* Create a data directory on the host system (outside the container) and mount as [volume](https://docs.docker.com/storage/volumes/)
   ```
   mkdir /my/own/datadir
   docker run --name some-postgres -v /my/own/datadir:/var/lib/postgresql/data -d postgres:tag
   ```

##### Restore database

* Prerequisite: the backup file is /my/path/backupfile.sql.gz
* Modify docker run from previous paragraph:
   ```
   docker run --name some-postgres -v /my/own/datadir:/var/lib/postgresql/data -v /my/path/backupfile.sql.gz:/tmp/backupfile.sql.gz -d postgres:tag
   ```
* Restore database
   ```
   docker exec -it some-postgres /bin/sh
   gunzip -c /tmp/backupfile.sql.gz |  psql -U postgres postgres
   ```
