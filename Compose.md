For most cases you'll want to use `Component.mount` which includes optimisations like using requestAnimationFrame. However sometimes you'll need something more direct. `compose` allows direct mounting and unmounting of virtual dom elements without waiting for the optimal time to do so. It's also not a component plugin, so the base virtual dom element does not have to be a component.

```js
var tree = dom('span', ['Hello World']);
var scene = compose(tree, {}, document.body);
scene.mount();
```

### compose(vnode, state, parentNode)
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

### scene.update(state)
Renders the component with new state. The component is rendered into a virtual dom tree, diffed against the last virtual dom tree and a patch is constructed which is applied to the browser dom.