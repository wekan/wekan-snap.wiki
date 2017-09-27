## Setup backup directory

Create backup directory and set permissions

```
$ sudo mkdir /var/snap/wekan/common/db-backups
$ sudo chmod 777 /var/snap/wekan/common/db-backups
```

Then logout and login, or reboot.

## Backup

As normal user:

```
$ wekan.database-backup
```

There is optional Backup file is optional parameter `$ wekan.database-backup BACKUPFILENAME`, if not passed backup is created in directory:

```
/var/snap/wekan/common/db-backups
```

To list existing backups in default directory, as normal user:

```
$ wekan.database-list-backups
```

## Restore backup

As normal user:

```
$ wekan.database-restore BACKUPFILENAME
```
