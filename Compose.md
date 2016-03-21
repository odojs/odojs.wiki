# Compose

`compose` allows direct mounting and unmounting of virtual dom elements and updating the tree.

```js
var tree = dom('span', ['Hello World']);
var scene = compose(tree, {}, {}, document.body);
scene.mount();
```

### compose(vnode, state, params, parentNode)
This method creates a scene object and renders `vnode` to `scene.target`.

```js
var span = dom('span', ['Hello World']);
var scene = compose(span);
var el = scene.target;
el.textContent = 'Hello New Zealand!';
```

### scene.mount()
If a `parentNode` was passed into `compose` this method can be used to `appendChild` the created browser dom element into the `parentNode`.

### scene.unmount()
If the scene has previously been mounted this method will remove the element and properly unmount all internal components.

### scene.update(state, params)
Renders the component with new state on the next available animation frame. The component is rendered into a virtual dom tree, diffed against the last virtual dom tree and a patch is constructed which is applied to the browser dom.

### scene.apply(state, params)
Like update but renders immediately.