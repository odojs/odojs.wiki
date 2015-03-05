# Hello world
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

# Edit button for text

```js
var odojs = require('odojs');
var component = odojs.component;
var dom = odojs.dom;
var hub = require('odo-hub');

var Action = component({ render: function(state) {
  return dom('button', { onclick: state.fn }, [state.text]);
}});

var Display = component({
  render: function(value) {
    return dom('div', [
      dom('span', [value]),
      Action({ text: 'Edit', fn: function(e) {
        return hub.emit('edit');
      }})
    ]);
  }
});

var Edit = component({
  render: function(value) {
    var proposedValue = value;
    return dom('div', [
      dom('input', {
        type: 'text',
        value: proposedValue,
        oninput: function(e) {
          proposedValue = e.target.value;
        }
      }),
      Action({ text: 'Save', fn: function(e) {
        return hub.emit('save', proposedValue);
      }}),
      Action({ text: 'Cancel', fn: function(e) {
        return hub.emit('cancel');
      }})
    ]);
  }
});

var App = component({
  render: function(state) {
    if (state.editing == null) {
      return Display(state.value);
    } else {
      return Edit(state.value);
    }
  }
});

var data = 'Thing';
var scene = App.mount(document.body, { value: data });

hub.every('edit', function(p, cb) {
  scene.update({ editing: true, value: data });
  cb();
});

hub.every('cancel', function(p, cb) {
  scene.update({ value: data });
  cb();
});

hub.every('save', function(p, cb) {
  data = p;
  scene.update({ value: data });
  cb();
});
```

# Leaflet Widget
```js
var odojs = require('odojs');
var component = odojs.component;
var widget = odojs.widget;
var dom = odojs.dom;
var L = require 'leaflet'

var Leaflet = widget({
  render: function() {
    return dom('div#map');
  },
  afterMount: function(el, state) {
    this.map = L.map(el).setView([state.lat, state.lng], state.zoom);
    var tiles = L.tileLayer('http://otile{s}.mqcdn.com/tiles/1.0.0/sat/{z}/{x}/{y}.jpg', {
      subdomains: '1234'
    });
    tiles.addTo(this.map);
    this.map.on('moveend', (function(_this) {
      return function() {
        var center = _this.map.getCenter();
        var zoom = _this.map.getZoom();
        var location = { lat: center.lat, lng: center.lng, zoom: zoom };
        hub.emit('leaflet moved to {lat}/{lng}/{zoom}', location);
      };
    })(this));
  },
  update: function(el, state) {
    // return a different dom element to replace the dom
    return el;
  },
  onUpdate: function(el, state) {
    this.map.setView([state.lat, state.lng], state.zoom);
  },
  beforeUnmount: function(el, state) {
    this.map.remove();
  }
});

// widgets can't be mounted directly, but can be used inside Components
var App = component({
  render: function(state) {
    return dom('div', [Leaflet(state)]);
  }
});

var scene = App.mount(document.body, { lat: 51, lng: 0, zoom: 8 });
```