The main goal of Lazy Rest is to provide all of the heavy lifting out of the box for creating REST APIs. MongoDB and oAuth are both ready to go right out of the box, and you can have a fully functional REST API without any configuration.

## Basic Usage
```js
var express = require('express'),
    app = express(),
    lazyRest = require('lazy-rest')(app);

app.use('/api', lazyRest.router());

app.listen(8080);
```