# HTTP forward configuration 

HTTP forward proxys are defined globaly in configuration as http sub-object:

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
			type: 'forward',
			port: 8080,
		},
	},
})};
```

gate.js HTTP engine can run multiple network instances in http object. Each instance has it owns name defined as a Javascript object key, which is **generalInterface** in our example.

Below are all options available for HTTP forwarding

```js
http: {
	generalInterface: {
		type: 'forward',
		isTproxy: false,
		address: "0.0.0.0", 
		port: 8080, 
		method: 'host', /* will be moved to proxyPass opcode */
		pipeline: 'forwardPipe',
		/* SSL part */
		ssl: true,
	},
},
```

1. **type** is the type of http interface, in our case you must define **forward**.
2. **isTproxy** activates tproxy implementation (true or false) for the instance. Activating this options will make your http service replying with the destination address used by the user. It allows transprent L7 OSI interception. This option is actually only supported under Linux systems and needs iptables rules. Default is false (off)
3. **address** is the service listening address, default 0.0.0.0
4. **port** is the service port, default 80
5. **method** is the forwarding method used to connect to source servers :
 * **host** : use the request host HTTP header with IP DNS resolving in order to emit connections
 * **tproxy-src-host** spoof the source address and use the IP DNS resolving to emit connections
 * **tproxy-src-dst** spoof the source and use the destination address to emit connections
 * **tproxy-dst**  do not spoof the source address but use the destination address to emit connections
6. **pipeline** is the name of the pipeline associated. //We need to explain it//

# HTTPS and SSL options
In order to activate SSL on the interface you must set **ssl** to **true**.

SSL options are provided by node.js for more information please look at [tls.createServer() function](http://nodejs.org/api/tls.html#tls_tls_createserver_options_secureconnectionlistener). 

* **ssl** enable or disable SSL on instance. default false.
* **pfx** A string or Buffer containing the private key, certificate and CA certs of the server in PFX or PKCS12 format. (Mutually exclusive with the key, cert and ca options.)
* **key** A string or Buffer containing the private key of the server in PEM format. (Required)
* **passphrase** A string of passphrase for the private key or pfx.
* **cert** A string or Buffer containing the certificate key of the server in PEM format. (Required)
* **ca** An array of strings or Buffers of trusted certificates in PEM format. If this is omitted several well known "root" CAs will be used, like VeriSign. These are used to authorize connections.
* **crl** Either a string or list of strings of PEM encoded CRLs (Certificate Revocation List)
* **ciphers** A string describing the ciphers to use or exclude.

More options could be applied please read node.js manual for further.
