## Setup backup directory

```
$ sudo su
$ cd /var/snap/wekan/common
$ mkdir db-backups
$ cd db-backups
$ chmod 777 .
$ exit
```

## Backup

As normal user:

```
$ cd /var/snap/wekan/common/db-backups
$ wekan.database-backup BACKUPFILENAME
```

Backup file is optional parameter, if not passed backup is created in directory:

```
/var/snap/wekan/common/db-backups
```

To list existing backups in default directory, as normal user:

```
$ cd /var/snap/wekan/common/db-backups
$ wekan.database-list-backups
```

## Restore backup

As normal user:

```
$ cd /var/snap/wekan/common/db-backups
$ wekan.database-restore BACKUPFILENAME
```
