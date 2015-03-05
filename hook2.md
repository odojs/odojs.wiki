A hook wraps another component and provides three callbacks to control how the dom changes. `enter` is called when the component is mounted, `exit` is called when it is unmounted and `transition` is called when the component is changed. All callbacks are optional.

Hooks are perfect for animating component changes.

Create a hook by passing a specification to the hook method.

```js
var Pane1 = component({ render: function(state) {
  return dom('p', ['PANE ONE ' + state.name]);
}});

var Pane2 = component({ render: function(state) {
  return dom('p', ['PANE TWO ' + state.name]);
}});

var Wizard = hook({
  enter: function(item, state, options) {
    // default behaviour
    item.mount();
  },
  transition: function(item1, item2, state, options) {
    if (options === 'forward') {
      animation.slideOutLeft(item1.target, function() {
        item1.unmount();
        animation.slideInRight(item2.target);
        item2.mount();
      });
    } else if (options === 'back') {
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
  exit: function(item, state, options) {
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

### vdom Hook(component, state, options)
Renders a representation of the hook in virtual dom. Normally only used within a Component.
```js
Wizard(Pane1, { name: 'Bob' }, 'forward);
```

### HookSpec.enter(item, state, options)
Called when the hook is rendered for the first time, or if a component has been newly passed in. `item.target` is the raw dom element. `item.mount()` should be called at some point to complete adding the element into the dom.
```js
// slide up into the page using the velocity animation library
enter: function (item, state, options) {
  item.target.style.display = 'none';
  velocity(item.target, { translateY: [0, '2000px'] }, { display: 'auto' });
  item.mount();
}
```

### HookSpec.transition(item1, item2, state, options)
Called when the component is different. `item1.target` and `item2.target` are the raw dom elements. `item1.unmount()` and `item2.mount()` should both be called at some point to complete the transition.

### HookSpec.exit(item, state, options)
Called when a component is set to null and when the hook is unmounted. When the hook is unmounted there is no time to animate as the dom element is removed immediately. `item.target` is the raw dom element. `item.unmount()` should be called at some point.