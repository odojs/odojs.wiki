# Examples

- [Hello world](#hello-world)
- [Edit button](#edit-button)
- [Leaflet Widget](#leaflet-widget)
- [Animated wizard](#animated-wizard)
- [Chat List](#chat-list)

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

# Edit button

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

# Animated wizard
```js
var odojs = require('odojs');
var component = odojs.component;
var hook = odojs.hook;
var dom = odojs.dom;
var velocity = require('velocity-animate');

var _reveal = function(el, cb, p) {
  el.style.display = 'none';
  return velocity({ e: el, p: p, o: {
    display: 'auto',
    duration: 300,
    complete: cb
  }});
};

var _depart = function(el, cb, p) {
  return velocity({ e: el, p: p, o: {
    visibility: 'hidden',
    duration: 300,
    complete: cb
  }});
};

var animation = {
  slideInRight: function(el, cb) {
    return _reveal(el, cb, { translateX: ['0px', '2000px'] });
  },
  slideInLeft: function(el, cb) {
    return _reveal(el, cb, { translateX: ['0px', '-2000px'] });
  },
  slideOutLeft: function(el, cb) {
    return _depart(el, cb, { translateX: ['-2000px', '0px'] });
  },
  slideOutRight: function(el, cb) {
    return _depart(el, cb, { translateX: ['2000px', '0px'] });
  }
};

var Pane1 = component({ render: function(state) {
  return dom('p', ['PANE ONE ' + state.name]);
}});

var Pane2 = component({ render: function(state) {
  return dom('p', ['PANE TWO ' + state.name]);
}});

var Wizard = hook({
  enter: function(item, state, params) {
    // default behaviour
    item.mount();
  },
  transition: function(item1, item2, state, params) {
    if (params === 'forward') {
      animation.slideOutLeft(item1.target, function() {
        item1.unmount();
        animation.slideInRight(item2.target);
        item2.mount();
      });
    } else if (params === 'back') {
      animation.slideOutRight(item1.target, function() {
        item1.unmount();
        animation.slideInLeft(item2.target);
        item2.mount();
      });
    } else {
      // default behaviour
      item1.unmount();
      item2.mount();
    }
  },
  exit: function(item, state, params) {
    // default behaviour
    item.unmount();
  }
});

var App = component({
  render: function(state) {
    return dom('div.wrapper.grid', [
      Wizard(state.component, state.state, 'forward')
    ]);
  }
});

var scene = App.mount(document.body, {
  component: Pane1,
  state: { name: 'Tim' }
});

setTimeout((function() {
  scene.update({
    component: Pane2,
    state: { name: 'Bob' }
  });
}), 3000);
```

# Chat List

```js
var hub = require('odo-hub');
var odojs = require('odojs');
var component = odojs.component;
var dom = odojs.dom;

var App = component({
  render: function(state, params) {
    var message = '';
    var input = function(e) {
      message = e.target.value;
    };
    var submit = function(e) {
      hub.emit('new {message}', { message: message });
      e.preventDefault();
    };
    return dom('div', [
      dom('ul',
        state.messages.map(function(m) { return dom('li', m); })
      ),
      dom('form', { onsubmit: submit }, [
        dom('input', { oninput: input, value: message,
          attributes: { type: 'text' }
        }),
        dom('button', { onclick: submit }, 'Send')
      ])
    ]);
  }
});

var state = { messages: [] };
var body = document.querySelector('body');
var scene = App.mount(body, state);

hub.every('new {message}', function(p, cb) {
  state.messages.push(p.message);
  scene.update(state);
  cb();
});
```