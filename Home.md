# Odo.js Documentation

Odo.js is a large collection of tiny modules that can be used together to build web applications.

- [Example](#example)
- [How does Odo.js fit in?](#how-does-odo-js-fit-in)
- [Overview](#overview)
- [Virtual Dom](#virtual-dom)

# Example
Hello world.

```js
var odojs = require('odojs');
var component = odojs.component;
var dom = odojs.dom;

var App = component({
  render: function(state) {
    return dom('span', ['Hello ' + state]);
  }
});

var scene = App.mount(document.body, 'World!');

setTimeout(function () {
  scene.update('New Zealand!');
}, 2000)
```

Check out the [getting started guide / handbook](https://github.com/odojs/odojs-handbook).

# How does Odo.js fit in?

Odo.js is inspired by [React](https://facebook.github.io/react/), [deku](https://github.com/segmentio/deku) and the [Relay](https://facebook.github.io/react/blog/2015/02/20/introducing-relay-and-graphql.html) [pattern](https://facebook.github.io/react/blog/2015/03/19/building-the-facebook-news-feed-with-relay.html).

Odo.js modules fit together to implement many desirable features of a modern javascript web framework:

- **[Isomorphic / Universal](http://nerds.airbnb.com/isomorphic-javascript-future-web-apps/)**. Odo.js components can execute in Node.js and in the browser allowing dom elements to be pre-rendered on the server speeding up the initial load of websites. The initial queries and query results (state) are also available to the browser.
- **Stateless Components**. Each component defines the information it needs and how to turn that information into dom elements.
- **Immutable State**. Parameters and state are passed into the components. Any changes to state and parameters are expected to be driven by events.
- **Custom Components**. Many existing frameworks require access to the dom and don’t work in a uni-directional data environment. Odo.js provides an extension point called [widgets](https://github.com/odojs/odojs/wiki/widget).
- **Custom Interactions**. Animations require access to the dom and control of when sub elements are added and removed from the dom. [Hooks](https://github.com/odojs/odojs/wiki/hook) provide this ability.
- **DOM Namespaces**. SVG and other elements require namespaces on elements and namespaces on attributes. These are all supported by the excellent [virtual-dom](https://github.com/Matt-Esch/virtual-dom) library that powers the virtual dom aspects of Odo.js.
- **Composition**. Components can include other components providing reuse and separation of concerns.
- **Routing**. The url is matched against patterns to generate parameters that are passed to components. Components can use this information to adjust their queries and output.
- **Querying**. [OdoQL](https://github.com/odojs/odoql) is an extensible collection of modules to define a JSON serializable query format. Queries can execute in the browser, on the server or be forwarded to another server.
- **Caching**. A running application’s queries are diffed and only queries that are new or changed are executed. Updates to data can use optimistic writes, presenting the data as updated while the request completes. Failure can rollback the data and take alternate actions, success can commit the optimistic write and does not require a re-query.
- **Batching**. All queries needed at the same time are batched together and sent to the server in one payload. Any further queries are dispatched and can cancel aspects of the initial batch while still preserving any additional data.
- **Custom Queries**. OdoQL is completely modular and extensible allowing any type of query to be represented.


# Overview

Odo.js is uni-directional which means any state changes need to be passed to a scene object. [Components](component) are expected to be purely functional, have no side effects and save no state. For this reason it's highly suggested to use another pattern or library for data changes. Using [odo-hub](https://github.com/odojs/odo-hub) for publish subscribe and [injectinto](https://github.com/odojs/injectinto) for dependency injection are good building blocks. [Odo Relay](https://github.com/odojs/odo-relay) is custom made to support OdoQL queries in Odo.js.

[Widgets](widget) and [Hooks](hook) are exceptions to the uni-directional data flow.

- [Components](component) are base building blocks for interfaces.
- [DOM](dom) defines a virtual dom tree that is applied to the browser dom by Odo.js.
- [Widgets](widget) are good for mounting existing javascript projects into Odo.js scenes.
- [Hooks](hook) are good for animating state changes.

Features of odojs are available off the root require.
```js
var odojs = require('odojs');
var component = odojs.component;
var widget = odojs.widget;
var hook = odojs.hook;
var dom = odojs.dom;
var svg = odojs.svg;
var partial = odojs.partial;
var compose = odojs.compose;
```



# Virtual Dom

Odo.js uses the excellent [virtual-dom](https://github.com/Matt-Esch/virtual-dom) library. Documentation for some parts of virtual-dom is not available in the official repository, however there is a [work in progress page for virtual-dom documentation](http://hackersome.com/p/littleloops/virtual-dom-docs-wip) that does a good job describing the internals.
