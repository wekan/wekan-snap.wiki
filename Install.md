[Ubuntu snap bug reports and feature requests](https://github.com/wekan/wekan-snap/issues)

# Install

```
$ sudo snap install wekan
```

IMPORTANT: SETUP [URL SETTINGS](#url-settings) BELOW, SO OPENING CARDS ETC WORKS CORRECTLY. More info at [Supported settings keys](https://github.com/wekan/wekan-snap/wiki/Supported-settings-keys).

**IMPORTANT: Wekan Snap is bleeding edge, so any commits made to the wekan repository are pushed to the snap directly. Decide for yourself if you want to run wekan snap in production**  


Make sure you have connected all interfaces, check more by calling

```
$ snap interfaces
```

Wekan has two services, to check status/restart/stop use systemd commands:

You can use these service commands:
- status
- start
- stop
- restart

MongoDB service:

```
$ sudo systemctl status snap.wekan.mongodb
```

Wekan service:

```
$ sudo systemctl status snap.wekan.wekan
```

## URL settings

[Nginx and Snap settings for https://example.com/wekan sub-url](https://github.com/wekan/wekan/wiki/Nginx-Webserver-Config)

Full URL to your Wekan, for example:

### Run Wekan on local network on selected port on computer IP address

```
$ sudo snap set wekan root-url="http://192.168.10.100:5000"
```

### Run Wekan only locally on selected port

```
$ sudo snap set wekan root-url="http://localhost:5000"
```

### Nginx or Caddy webserver in front of Wekan

[Nginx](https://github.com/wekan/wekan/wiki/Nginx-Webserver-Config) or [Caddy](https://github.com/wekan/wekan/wiki/Caddy-Webserver-Config) is in front, full URL to real web address URL of Nginx or Caddy.

```
$ sudo snap set wekan root-url="https://example.com"
```

or

```
$ sudo snap set wekan root-url="https://example.com/wekan"
```

## Port settings

Localhost port where Wekan is running. This does not need to be exposed to Internet when running behind Nginx or Caddy.

```
$ sudo snap set wekan port="<your_port>"
```

## Restart Wekan after changes

```
$ sudo systemctl restart snap.wekan.wekan
```

## If it's not working

Probably you'll use the mongodb port for another app, then, change it too:

```
$ sudo snap set wekan mongodb-port=27019
$ sudo snap disable wekan
$ sudo snap enable wekan
```

When running without any additional settings, Wekan is at http://localhost:8080

## Setting Snap Core Update Schedule

You will probably want to restrict the snap updates to specific time-windows. You can do this by calling: 

```
$ sudo snap set core refresh.schedule=02:00-04:00
```

## Troubleshooting Email

[Troubleshooting Email](https://github.com/wekan/wekan/wiki/Troubleshooting-Mail)