# Component

Create a component by passing a specification to the component method. This specification should have a `render` method that takes state and returns virtual dom nodes.

```js
var Input = component({
  render: function(state) {
    return dom('input', { attributes: { type: 'text', value: state } });
  }
});
```

### vdom = ComponentSpec.render(state, params)
Input state and parameters and return virtual dom. Other Components can be called and passed unique values or portions of state and params.

### vdom = Component(state, params)
Renders a portion of virtual dom. Normally only used within a Component. In this example we're using the `Input` component multiple times within our `App` component, passing each instance different state.
```js
var Input = component({
  render: function(state) {
    return dom('input', { attributes: { type: 'text', value: state } });
  }
});
var App = component({
  render: function(state) {
    return dom('div', [
      // vdom = Component(state)
      Input(state.name),
      Input(state.age)
    ]);
  }
});
scene = App.mount(document.body, { name: 'Bob', age: '43' });
```

### scene = Component.mount(dom, state, params)
Mounts a Component into the browser's dom. Returns a scene object used to update or remove.
```js
scene = App.mount(document.body, { name: 'Bob', age: '43' });
```

### scene.update(state, params)
Renders the Component with new state. The Component is rendered into a virtual dom tree, diffed against the last virtual dom tree and a patch is constructed which is applied to the browser dom.
```js
scene.update({ name: 'Sue', age: '33' });
```

### scene.unmount()
Applies an empty patch, unmounting all Widgets and removing all Components from the browser dom.
```js
scene.unmount()
```

### string = Component.stringify(state, params)
Renders the Component as a string. Widgets and hooks return empty string. Can be used in Node.js on the server.
```js
var Test = component({
  render: function(state) {
    return dom('span', state);
  }
});
var output = Test.stringify('test');
// output = "<span>test</span>"
```