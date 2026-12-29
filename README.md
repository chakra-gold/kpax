kpax - v0.0.5
====

Ultralight and fastest RESTful for NodeJS/Express/AngularJS

REST-style routes (`get`, `post`, `put`, `head`, `del`) served over socket.io instead of plain HTTP. The server module (`kpax.js`) binds to an Express/http server; `client.js` is a Node client that caches `get`/`head` answers in Redis; `examples/angular/` is an Express 4 app that uses the `angular-kpax` Bower module in the browser.

## Recap (2014–2016)

- **April–July 2014**: first version, then authentication, a Node client with Redis cache (v0.0.2), Express 4 support, client↔server↔client ("triangular") communication, the Angular example and v0.0.5.
- **April 2016**: dependency update only, `socket.io` ^0.9.16 → ^1.4.5 and `hiredis` ^0.1.16 → ^0.4.1.
- **Status:** stopped, no commits since 27/04/2016. The server code still uses socket.io 0.9 APIs (for example `socket.manager.handshaken`) and the client still depends on `socket.io-client` ^0.9.16; the 2016 commit changed only `package.json`.

### Instalation:
```bash
$ npm install --save kpax
```

### Example:
```javascript
var http = require('http');
var express = require('express');
var app = express();
var server = http.createServer(app);
var kpax = require('kpax')(server);

// methods: [get, post, put, head, del]
kpax.get('/something', function(req, res) {
  if(req.params.id) {
    findById(req.params.id, function(err, ret) {
      res.send(ret);
    });
  } else {
    res.send('not found')
  }
});

// or using kpax-prefix on express
app.post('kpax:/something', function(req, res) {});
```

### Angular example:
```bash
$ cd examples/angular
$ npm install
$ npm start
```

History: [CHANGELOG.md](CHANGELOG.md).

**Copyright (c) 2014 Dg Nechtan**

MIT
