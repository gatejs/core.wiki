# HTTP reverse configuration 

HTTP reverse proxys are defined globally in configuration as http sub-object.
The major difference between forward & reverse proxy is that reverse mode well knowns websites passing.
Then, in case of using reverse proxy you will have to define websites. Website creation is explained below.

As forward proxy, reverse proxy needs a global configuration.

Here is a base example:
```js
var serverConfig = function(bs) { return({
	serverProcess: 4,
	hostname: "testServer0",
	runDir: "/tmp/gatejs",
	dataDir: "/path/to/dataDir",
	logDir: "/var/log/gatejs",

	http: {
		generalInterface: {
			type: 'reverse',
			port: 80,
		},
	},
})};
```

As in forward proxy mode, gate.js HTTP engine can run multiple network instances in http object. Each instance has it owns name defined as a Javascript object key, which is **generalInterface** in our example.

Below options for HTTP reversing

```js
http: {
	generalInterface: {
		type: 'reverse',
		address: "0.0.0.0", 
		port: 80, 
		/* SSL part */
		ssl: false,
	},
},
```

1. **type** is the type of http interface, in our case you must define **reverse**.
3. **address** is the service listening address, default 0.0.0.0
4. **port** is the service port, default 80

# Website configuration

# HTTPS and SSL options
