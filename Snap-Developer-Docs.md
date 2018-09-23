[Snap Edge ChangeLog](https://github.com/wekan/wekan/blob/edge/CHANGELOG.md)

If you:
- are developer
- do have backups
- are not testing with production data

You can try bleeding edge version of Wekan snap, that contains cool new features, and is usually broken in many ways.

This is how you can try snap edge channel:
```
sudo snap refresh wekan --edge --amend
```
This is how to change back to snap stable channel, that most Wekan users have installed:
```
sudo snap refresh wekan --stable --amend
```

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
