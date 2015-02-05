# Basic configuration

```js
var serverConfig = function(gcnf) { return({
	serverProcess: 4,
	userId: 'proxy',
	groupId: 'proxy',
	adminName: 'Gatejs',
	adminMail: 'some@mail.com',
	hostname: "testServer0",
	runDir: "/tmp/gatejs",
	dataDir: "/path/to/dataDir",
	logDir: "/var/log/gatejs",
	confDir: "/etc/gatejs",
	hostsFile: "/etc/gatejs/hosts",
})};

module.exports = serverConfig;
```

* **serverProcess** is the number of processes to run in the case of using multi-core CPUs, default automatic adjustment. 
* **userId** is the user id used to jail process with setuid()
* **groupId** is the user id used to jail process with setgid()
* **adminName** defines the name of the technical gatejs admin
* **adminMail** defines the mail of the technical contact
* **hostname** is the name of the gate.js instance. This information is important when using gate.js inside a cluster
* **runDir** is the running directory use to store different files such as sockets, pipes... there is no default value.
* **dataDir** is the global data directory. It will store files such as cached files or proxy temporary
* **logDir** is the logging directory use to store log files
* **confDir** is the directory to store specific gate.js configuration files
* **hostsFile** is an optionnal configuration to specify the path to a surrogate /etc/hosts file

# Agents
Agents are made to keep alive connections made by gatejs.

```js
var serverConfig = function(gcnf) { return({
	// [[..]]
	agent: {
		http: 30,
		https: 30,
		httpTproxy: 30,
		httpsTproxy: 30,
	},
})};

Default value for these parameters is 15 connexions per address:port.

module.exports = serverConfig;
```

# Configuration references

* [HTTP forward proxy](ConfigurationHttpForward)

