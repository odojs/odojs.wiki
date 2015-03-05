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