The main goal of Lazy Rest is to provide all of the heavy lifting out of the box for creating REST APIs. MongoDB and oAuth are both ready to go right out of the box, and you can have a fully functional REST API without any configuration.

## Basic Usage
```js
var express = require('express'),
    app = express(),
    lazyRest = require('lazy-rest')(app);

app.use('/api', lazyRest.router());

app.listen(8080);
```

## API

### `lazy-rest(app, [db, passport])`

| argument   | required | description |
|------------|----------|-------------|
| `app`      | required | Your [Express](https://www.npmjs.com/package/express) app. |
| `db`       | optional | A [Mongoose](https://www.npmjs.com/package/mongoose) connection for automatic schema-to-endpoint creation. |
| `passport` | optional | A [Passport](https://www.npmjs.com/package/passport) instance for using oAuth2 with your API. |

An object is returned with 3 methods. Each method takes a configuration object for customization.

#### `router([opts])`

#### `db([opts])`

#### `auth([opts])`