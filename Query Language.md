# Query Language

OdoQL is an extendible, composable and modular JSON query language.

- [Example](#example)
- [How does OdoQL fit in?](#how-does-odoql-fit-in)
- [Extensions](#extensions)
- [Multiple Queries](#multiple-queries)
- [Caching](#caching)
- [Dynamic](#dynamic)

# Example
This example is a query to show the street address of houses that are greater than 1000 square feet from a csv file hosted on the web. The resulting JSON structure can be executed in the browser or executed on the server.

```js
var ql = require('odoql');
ql = ql
  .use('csv')
  .use('http');

var query = ql('http://samplecsvs.s3.amazonaws.com/Sacramentorealestatetransactions.csv')
  .http()
  .csv({
    header: true,
    skipEmptyLines: true
  })
  .assign({
    sq__ft: ql.asFloat(ql.ref('sq__ft'))
  })
  .filter(ql.gt(ql.ref('sq__ft'), 1000))
  .shape({
    street: true
  })
  .query();
```

Execute an OdoQL query:
```js
// query is defined above

var exe = require('odoql-exe');
exe = exe()
  .use(require('odoql-csv'))
  .use(require('odoql-http'));

var run = exe.build(query);

run(function(err, results) {
  console.log(results);
});
```


# How does OdoQL fit in?

OdoQL is inspired by [GraphQL](http://graphql.org) and is intended to work with [Odo.js](home) through the [Relay](relay) pattern.

- **Declarative**. Queries are first class, serialisable objects and can be definied, manipulated, aggregated, stored and logged. Many queries can be grouped together and executed at the same time. This reduces the round-trips a Single Page Application often needs when loading multiple datasources.
- **Composable**. Complex operations can be built from several simplier operations in an expression.
- **Modular**. OdoQL has many independent modules that extend the language through an API.


# Extensions

- [odoql-csv](https://github.com/odojs/odoql-csv)
- [odoql-fs](https://github.com/odojs/odoql-fs)
- [odoql-http](https://github.com/odojs/odoql-http)
- [odoql-localstorage](https://github.com/odojs/odoql-localstorage)
- [odoql-store](https://github.com/odojs/odoql-store)
- [odoql-time](https://github.com/odojs/odoql-time)
- [odoql-yaml](https://github.com/odojs/odoql-yaml)


# Multiple Queries

Queries provided as named properties on an object can be built and executed together.

```js
var ql = require('odoql');
ql = ql
  .use('csv')
  .use('http');

var queries = {
  query1: (ql('http://samplecsvs.s3.amazonaws.com/Sacramentorealestatetransactions.csv')
    .http()
    .csv({
      header: true,
      skipEmptyLines: true
    })),
  query2: 'static value'
};

var exe = require('odoql-exe');
exe = exe()
  .use(require('odoql-csv'))
  .use(require('odoql-http'));

var build = require('odoql-exe/buildqueries');
build(exe, queries)(function (errors, results) {
  console.log(errors);
  console.log(results);
});
```


# Caching

Multiple queries can be cached.

```js
var ql = require('odoql');
ql = ql
  .use('csv')
  .use('http');

var queries = {
  query1: (ql('http://samplecsvs.s3.amazonaws.com/Sacramentorealestatetransactions.csv')
    .http()
    .csv({
      header: true,
      skipEmptyLines: true
    })),
  query2: 'static value'
};

var exe = require('odoql-exe');
exe = exe()
  .use(require('odoql-csv'))
  .use(require('odoql-http'));

var cache = require('odoql-exe/cache');
cache = cache(exe);
cache.on('result', function (result) {
  console.log(result);
});
cache.run(queries);
// won't run the queries again - will load from cache
cache.run(queries);
```


# Dynamic

Any query that is not understood by the current OdoQL Exe environment can be intercepted by the dynamic module, and those queries can be executed in another way. This is used to post queries to the server from the browser when using [Relay](relay).

```js
var ql = require('odoql');
ql = ql
  .use('store');

var queries = {
  query1: ql([1, 2, 3, 4]).count().query(),
  query2: ql.store('dataset')
};

var dynamic = require('odoql-exe/dynamic');

var exe = require('odoql-exe');
exe = exe()
  .use(dynamic(function(keys, queries, cb) {
    console.log(queries);
    cb(null, queries);
  }));

var cache = require('odoql-exe/cache');
cache = cache(exe);

cache.on('result', function(result) {
  console.log(result);
});

cache.run(queries);
```


- [OdoQL Examples](https://github.com/odojs/odoql/tree/master/examples) contain some examples of OdoQL.
- [Odo.js Handbook](https://github.com/odojs/odojs-handbook) is an example of how OdoQL can be used in a web framework.
