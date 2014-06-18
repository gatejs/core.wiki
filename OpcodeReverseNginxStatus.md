Opcode used to mimics nginx stub status page. It only works in reverse proxy operation.

This opcode blocks then a special location has to be performed in site configuration.

No options provided.

```js
locations: [
	{ 
		name: 'status',
		regex: /^\/status/,
		pipeline: [
			['nginxStatus'],
		]
	}
],
```
