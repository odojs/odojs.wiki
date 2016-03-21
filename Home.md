# Odo.js Documentation

Check out the [getting started guide / handbook](https://github.com/odojs/odojs-handbook).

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

# Virtual Dom

Odo.js uses the excellent [virtual-dom](https://github.com/Matt-Esch/virtual-dom) library. Documentation for some parts of virtual-dom is not available in the official repository, however there is a [work in progress page for virtual-dom documentation](http://hackersome.com/p/littleloops/virtual-dom-docs-wip) that does a good job describing the internals.