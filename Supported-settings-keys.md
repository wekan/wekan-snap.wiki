## Wekan supports settings keys

values can be changed by calling

```
$ snap set wekan <key name>='<key value>'

```
list of supported keys:

```
mongodb-bind-unix-socket:   mongodb binding unix socket:
		Default behaviour will preffer binding over unix socket, to
		disable unix socket binding set value to 'nill' string
		To bind to instance of mongo provided through contect
		interface set to relative path to the socket inside
		shared directory.
		No value set, using default value: '/var/snap/wekan/8/share'
mongodb-bind-ip:mongodb binding ip address: eg 127.0.0.1 for localhost
		If not defined default unix socket is used instead
		No value set, using default value: ''
mongodb-port:   mongodb binding port: eg 27017 when using localhost
		No value set, using default value: '27019'
mail-url:	wekan mail binding
		No value set, using default value:
		'smtp://user:pass@mailserver.examples.com:25/'
mail-from:	wekan's admin mail from name email address
		No value set, using default value: 'wekan-admin@example.com'
root-url:	wekan's root url, eg http://127.0.0.1, https://example.com,
		https://wekan.example.com, http://example.com/wekan
		No value set, using default value: 'http://127.0.0.1'
	port:   port wekan is exposed at
		No value set, using default value: '8080'
	disable-mongodb:   Disable mongodb service: use only if binding to
		database outside of the snap. Valid values: [true,false]
		No value set, using default value: 'false'
```

For changes to take effect restart wekan service,
if mongodb key was change also restart mongodb service, before restarting wekan
to restart mongodb:

```
$ sudo systemctl restart snap.wekan.mongodb
```

To restart wekan: 

```
$ sudo systemctl restart snap.wekan.wekan
```
