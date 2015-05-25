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

Lazy REST is able to provide Mongoose and Passport, but gives you the option of passing in your own instances in case you need some special configuration. For most cases, though, only `app` is necessary.

An object is returned with 3 methods that each take a configuration object, and return a middleware function for Express. `router()` is the only required method, but additional functionality can be added by using the others. 

#### `router([opts])`

Searches the `./api` directory for javascript files named after valid HTTP methods. (ie. `get.js`, `post.js`, `put.js`, etc.) The paths to each of these files becomes the endpoint URI. For example, `./api/path/to/endpoint/get.js` becomes `GET /api/path/to/endpoints`. It's important to note that the `/api/` part of the endpoint isn't actually mapped to the `./api` directory. Both the root directory (`./api`) and the prefix to the endpoints (`/api/`) are configurable, and they do not have to match. The root directory defaults to `./api`, but it can be changed with the config object:

| option        | default   | description |
|---------------|-----------|-------------|
| `root`        | `"./api"` | The path, relative to your node entrypoint, in which to search for endpoint definitions. |
| `paramPrefix` | `":"`     | Lazy REST supports the same parameter syntax as Express, (`/path/:paramName`), but some systems don't allow the ":" character in directory names. You can use this option to set the character to whatever your system will support. For example, `/path/$paramName` will become `/path/:paramName` if you set `paramPrefix` to `"$"`.

#### `db([opts])`

| option    | default       | description |
|-----------|---------------|-------------|
| `root`    | `"./db"`      |  |
| `host`    | `"127.0.0.1"` |  |
| `db`      | `"lazy-rest"` |  |
| `port`    | `2701`        |  |
| `options` | `{}`          |  |

#### `auth([opts])`
| option          | default                    | description |
|-----------------|----------------------------|-------------|
| `sessionSecret` | `Super Secret Session Key` |  |
| `scopes`        | `{ profile: "..." }`       |  |
| `UserSchema`    | `{}`                       |  |