[Snap Edge ChangeLog](https://github.com/wekan/wekan/blob/edge/CHANGELOG.md)

If you:
- are developer
- do have backups
- are not testing with production data

You can try bleeding edge version of Wekan snap, that contains cool new features, and could be broken in many ways. Please [report bugs](https://github.com/wekan/wekan-snap/issues) with "Wekan Snap Edge v1.x.x" with correct version number in issue number.

This is how you can try snap edge channel:
```
sudo snap refresh wekan --edge --amend
```
This is how to change back to snap stable channel, that most Wekan users have installed:
```
sudo snap refresh wekan --stable --amend
```
Wekan stable versions are numbered v1.x

## Wekan code repo edge branch

https://github.com/wekan/wekan/tree/edge

## Other docs

* [Adding Snap settings to code](https://github.com/wekan/wekan/wiki/Adding-new-Snap-settings-to-code)
* [Wekan Developer Docs](https://github.com/wekan/wekan/wiki/Developer-Documentation)

## Docker

There is also docker edge tag.
```
image: quay.io/wekan/wekan:edge
```
Change it to docker-compose.yml file at https://github.com/wekan/wekan-mongodb

More Docker info: https://github.com/wekan/wekan/wiki/Docker
