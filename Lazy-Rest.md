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

<table>
  <tr>
    <th colspan="2">argument</th>
    <th>description</th>
  </tr>
  <tr>
    <td><code>app</code></td>
    <td>Required</td>
    <td>Your [Express](https://www.npmjs.com/package/express) app</td>
  </tr>
  <tr>
    <td><code>db</code></td>
    <td>Optional</td>
    <td>A [Mongoose](https://www.npmjs.com/package/mongoose) connection</td>
  </tr>
  <tr>
    <td><code>passport</code></td>
    <td>Optional</td>
    <td>A [Passport](https://www.npmjs.com/package/passport) instance</td>
  </tr>
</table>

#### `router([opts])`

#### `db([opts])`

#### `auth([opts])`