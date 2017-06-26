Welcome to the wekan-snap wiki!

wekan-snap-start.sh

```
sudo snap enable wekan-ondra
sudo snap connect wekan:network
sudo snap connect wekan:network-bind
```

wekan-snap-stop.sh
```
snap disconnect wekan:network-bind
snap disconnect wekan:network
snap disable wekan
```

[Wekan snap help source code](https://github.com/wekan/wekan-snap/blob/master/snap-src/wekan-help)