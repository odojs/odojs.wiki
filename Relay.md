# Odo Relay

Odo Relay provides a uni-directional data flow, allowing [Odo.js](home) components to return [OdoQL](query language) queries that specify the expected contents of the state argument.

- [Example](#example)
- [How does Odo Relay fit in?](#how-does-odo-relay-fit-in)
- [Optimistic updates](#optimistic-updates)


# Example

```js
var odojs = require('odojs');
var component = odojs.component;
var hub = odojs.hub;
hub = hub();
var dom = odojs.dom;
// enable the query method on components
component.use(require('odoql/odojs'));

// an in-browser store of random messages
var messages = ['World', 'New Zealand', 'React'];
var store = require('odoql-store');
store = store()
  .use('message', function(params, cb) {
    cb(null, messages[Math.floor(Math.random() * messages.length)]);
  });

// OdoQL with the ability to query stores
var ql = require('odoql');
ql = ql
  .use('store');

// A component that asks for a message and renders a result
var router = component({
  query: function(params) {
    return {
      message: ql.store('message')
    };
  },
  render: function(state, params, hub) {
    var click = function(e) {
      e.preventDefault();
      return hub.emit('update');
    };
    return dom('div', [
      "Hello " + state.message + " ",
      dom('button', { onclick: click }, 'Update')
    ]);
  }
});

// The OdoQL execution environment
var exe = require('odoql-exe');
exe = exe({ hub: hub })
  .use(store);

// Wire up the relay scene
var relay = require('odo-relay');
var root = document.querySelector('#root');
var scene = relay(root, router, exe, { hub: hub });

// On update, update the scene
hub.every('update', function(params, cb) {
  scene.update(params);
  cb();
});

// Update the scene for the first time (needed)
scene.update({});
```


# How does Odo Relay fit in?

Odo Relay is a pattern to simplify the lifecycle of components accessing data. Odo Relay is inspired by the [Relay](https://facebook.github.io/react/blog/2015/02/20/introducing-relay-and-graphql.html) [pattern](https://facebook.github.io/react/blog/2015/03/19/building-the-facebook-news-feed-with-relay.html) for react.

Components delcare queries they want satisfied. Queries across the application are aggregated and executed. The results are passed back to the components who return virutal dom which is rendered into html. Adding events and page routes the full normal flow is:

1. Page load or page change is detected
2. The page handler defines parameters (intent)
3. Parameters are passed to query methods on components
4. Components can call child components and aggregate queries
5. Queries are executed on the server
6. Query results are passed to components as state along with the original parameters
7. Components return virtual dom which is rendered to the screen
8. Events published on the hub are handled by event handlers
9. Event handlers update the scene with new parameters
10. The cycle continues


# Optimistic updates

Changes posted to the server can be made immediately to the cached query results.

```js
// relay setup defined in above example
// ...

var request = require('superagent');
hub.every('update user', function (user, cb) {
  cb();
  // show the user as already updated while waiting for the request to finish
  var layer = scene.layer({user: user});
  scene.update();

  // post to the server
  request
    .post('/user/update')
    .send(user)
    .end(function (res) {
      if (err || !res.ok) {
        console.error(err);
        layer.rollback();
        scene.update();
      }
      layer.commit();
    });
});

```


# Oneshot

*Details coming soon*
