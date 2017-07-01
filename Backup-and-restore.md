## Backup

```
$ wekan.database-backup BACKUPFILENAME
```

Backup file is optional parameter, if not passed backup is created in directory:

```
/var/snap/wekan/common/db-backups
```

To list existing backups in default directory:

```
$ wekan.database-list-backups
```

## Restore backup

```
$ wekan.database-restore <path to backup>
```
