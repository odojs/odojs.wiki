# API

Portions of odojs are available off the root require.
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

Odojs uses the excellent [virtual-dom](https://github.com/Matt-Esch/virtual-dom) library. Documentation for some parts of virtual-dom is not available, with this library it shouldn't be needed, but just in case there is a [work in progress page for virtual-dom documentation](http://hackersome.com/p/littleloops/virtual-dom-docs-wip) that does a good job describing the internals.