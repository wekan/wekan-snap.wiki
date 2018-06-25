[Wekan snap bug reports and feature requests](https://github.com/wekan/wekan-snap/issues)

# Distro specific info how to install Snap on 64bit Linux

https://snapcraft.io

- Debian, Ubuntu and Linux Mint based distro
- Arch
- Fedora
- Solus
- OpenSUSE
- Gentoo
- Manjaro
- Elementary OS
- CentOS 7, instructions below

# Install Wekan

### 1) Use root
```
sudo su
```

### 2) Install snap

a) Debian or Ubuntu
```
apt install snapd
```

b) CentOS 7

Source: [Experimental CentOS7 snap](https://copr.fedorainfracloud.org/coprs/ngompa/snapcore-el7/) and [Forum post](https://forum.snapcraft.io/t/install-snapd-on-centos/1495/21)

```
yum makecache fast

yum install yum-plugin-copr epel-release

yum copr enable ngompa/snapcore-el7

yum install snapd

systemctl enable --now snapd.socket
```

c) Other distros

See [Snapcraft website](https://snapcraft.io).

### 3) Install Wekan. Set URL like (subdomain.)example.com(/suburl)
```
snap install wekan

snap set wekan root-url="https://example.com/something"
```

### 4) Set port where Wekan runs, for example 80 if http, or local port 3001, if running behing proxy like Caddy
```
snap set wekan port='3001'

systemctl restart snap.wekan.wekan
```

### 5) Install all Snap updates automatically between 02:00AM and 04:00AM
```
snap set core refresh.schedule=02:00-04:00
```

# Optional: Install Caddy - Every Site on HTTPS

a) Personal non-commercial use only, included

b) Commercial use: see https://caddyserver.com/products/licenses
   and [commercial usage issue](https://github.com/wekan/wekan-snap/issues/39),
   contact Wekan maintainer x@xet7.org about how to enable commercial version
   of caddy.


### 6) Add domain to Caddy config
```
nano /var/snap/wekan/common/Caddyfile
```

### 7) Replace first top line of text with (subdomain.)example.com(/suburl), without any beginning of http/https
```
example.com/wekan
```
[MORE Caddyfile EXAMPLES](https://github.com/caddyserver/examples)

Another example with of multiple websites:
```
boards.example.com {
	proxy / localhost:3001 {
	  websocket
	  transparent
	}
}

# Static directory listing.
# Files have these permissions:
#   chown root:root /var/snap/wekan/common/download.example.com
download.example.com {
	root /var/snap/wekan/common/download.example.com
	browse
}
```

### 8) Enable Caddy automatic https
```
snap set wekan caddy-enabled='true'
```

### 9) Done.

For alternative settings, see [Supported Settings Keys](https://github.com/wekan/wekan-snap/wiki/Supported-settings-keys)


## MongoDB CLI

1) Install MongoDB 3.2.x tools, and run on CLI:

`mongo --port 27019`

## Automatic upgrades of Wekan

Automatic upgrades happen sometime after Wekan is released, or at scheduled time, or with `sudo snap refresh`

***


# Older install docs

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