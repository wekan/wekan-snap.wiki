If you are in a hurry to update Snap from WeKan Stable to newest WeKan Candidate, to see does update work or not.


## From WeKan Stable to Candidate

### Preparation

1. Problems usually are only, are attachments visible or not. You could use [nosqlbooster](https://github.com/wekan/wekan/wiki/Backup#using-nosqlbooster-closed-source-mongodb-gui-with-wekan-snap-to-edit-mongodb-database) to save attachments to files, and export JSON to textfiles, before trying to update. There could also be files at `/var/snap/wekan/common/files` or other subdirectories.

2. ssh to your server
```
ssh wekanserver
```
3. Save snap settings and set it as executeable
```
sudo snap get wekan > snap-settings.sh

chmod +x snap-settings.sh
```
4. Edit `snap-settings.sh` to look like this, with nano or similar:
```
sudo snap set wekan root-url='https://wekan.example.com'
sudo snap set wekan port='80'
```
At nano, Save: Ctrl-o Enter

At nano. Exit: Ctrl-x

5. Download newest MongoDB tools that will work with MongoDB 5.x, but do not install it yet:

https://www.mongodb.com/try/download/database-tools

For example [mongodb-database-tools-ubuntu2204-x86_64-100.6.1.deb](https://fastdl.mongodb.org/tools/db/mongodb-database-tools-ubuntu2204-arm64-100.6.1.deb)

### Upgrade

6. Stop wekan app
```
sudo snap stop wekan.wekan
```
7. Use WeKan Stable Snap mongodump version for dumping database
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/snap/wekan/current/lib/x86_64-linux-gnu

export PATH="$PATH:/snap/wekan/current/bin"

mongodump --port 27019
```
8. Move common directory contents. There are raw database files and maybe some attachments.
```
sudo snap stop wekan

sudo mkdir common

sudo mv /var/snap/wekan/common/* common/

sudo rm -rf /var/snap/wekan/common/*
```
9. Change from Stable to Candidate
```
sudo snap refresh wekan --channel=latest/candidate
```
10. Exit ssh and connect again, to not use old mongodump version anymore
```
exit

ssh wekanserver
```
11. Install mongodb tools:
```
sudo dpkg -i mongodb-database-tools-ubuntu2204-x86_64-100.6.1.deb

sudo apt -f install
```
12. Restore
```
sudo snap stop wekan

sudo snap start wekan.mongodb

mongorestore --drop --port 27019
```


## From WeKan Gantt GPL to WeKan Candidate

- This is discontinued, Gantt features will be later added to WeKan MIT version.
- Gantt version files are instead at `/var/snap/wekan-gantt-gpl/`
- Gantt snap name is wekan-gantt-gpl



