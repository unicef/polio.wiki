There have a [started guide](https://blog.risingstack.com/the-react-way-getting-started-tutorial/), to show things about React.

React is really simple but powerful, and something should be cleared about using React to develop the UI.

### JSX is not a template

In React code, `JSX` just be used as syntactic sugar, when we write code in JSX.
``` js
<div> Hello {this.props.name} </div>;
```
With compiler tools' help, it will be transformed to the code below. ( the JSTransform is replaced by the Babel [1](http://facebook.github.io/react/blog/2015/06/12/deprecating-jstransform-and-react-tools.html) )
``` js
React.createElement("div", null, "Hello ", this.props.name)
```
And factly calling the API of Virtual DOM,
other library, like [virtual-dom](https://github.com/Matt-Esch/virtual-dom),
both expose the API as:
``` js
createElement(DOMTagOrCustomComponentTag, propsObject [,child][,child][,child])
```
This is a high-level description for DOM structure,
and will transform the tree to HTML DOM, if the code is running in browser or other DOM environment.

This point is important for writing React Component.

As icons in this project. now use the [font-awesome](https://fortawesome.github.io/Font-Awesome/).
the usage:
``` html
<i class="fa fa-download fa-lg"></i>
```
html classes will be used for expressing different type of icon, different size of icon.
In template-engine's way, that is fine to put the class set in where need to used.

But in React, prefer to create a Component to make it reusable.
``` js
<FaIcon type='download' size='lg'/>
```
And the `propTypes` will be a good thing to make the props' inputs in the correct type and value;
``` js
propTypes: {
  type: PropTypes.string.isRequired,
  size: PropTypes.oneOf(['lg', '2x', '3x', '4x', '5x']),
  animate: PropTypes.oneOf(['spin', 'pulse'])
}
```
Other common components should follow this way, For now this project choose the [foundation](http://foundation.zurb.com/).
We can create Components to make the foundation's classes easy to be mixed.

`Row` and `Col` for it's grid system.
`Button` for it's buttons
...

Of course, for our own UI Components, we can create them in this way, too.
So-called Component-driven Development.

### The Lifecycle of React Component

<https://facebook.github.io/react/docs/component-specs.html>

Lifecycle of React Component is another thing we must know.
For one Component, there are only three way to update component's changes.

### Mount

When the component be `first created` a instance in other component context.
the mount cycle will be run once.
``` js
/**
 * in ES6 class way, use static prop `defaultProps` instead.
 * class Component extends React.Component {
 *   static defaultProps = {}
 *   render(){
 *     return null;
 *   }
 * }
 **/
getDefaultProps()
/**
 * in ES6 class way, initial the `state` in constructor
 * class Component extends React.Component {
 *   constructor(props, context) {
 *     super(props, context),
 *     this.state = {}      
 *   }
 *   render(){
 *     return null;
 *   }
 * }
 **/
getInitialState()
componentWillMount()
render()
componentDidMount()
```

Notice: sometimes we have to handle the DOM manually (like user `React.findDOMNode`), we need to make sure, this behavior be triggered after `componentDidMount`,

### Update

When components' props are updated, or self's states are updated (`setState({})` or `forceUpdate()`),
the Update Cycle will be run for each.

``` js
componentWillReceiveProps(nextProps, nextState)
shouldComponentUpdate(nextProps, nextState) // return true or false
componentWillUpdate(nextProps, nextState) // only when shouldComponentUpdate return true, will continue
render()
componentDidUpdate(prevProps, prevState)
```
### Unmount

When Component is destroyed, run Unmount Cycle once.

``` js
componentWillUnmount()
```

the `componentWillUnmount` hook is usually used with `componentWillMount` hook.
When add some listen events or initial some data in `componentWillMount`;
Should remove the listen events or destroy the data in `componentWillUnmount`.

And in mixins, the lifecycle hooks will have some rules link below:

``` js
{
  componentDidMount: mixin.MANY,
  componentWillMount: mixin.MANY,
  componentWillReceiveProps: mixin.MANY,
  shouldComponentUpdate: mixin.ONCE,
  componentWillUpdate: mixin.MANY,
  componentDidUpdate: mixin.MANY,
  componentWillUnmount: mixin.MANY,
}
```
For others, should declare once.

### Flux and Flux-mutations

Since Facebook show the framework [Flux](https://facebook.github.io/flux/docs/overview.html#content)
to help developers to build UI, with the one-direction data flow.

But it is a bit complex to use. it may be a pattern, and not a real framework.

So the community create something to make Flux more easier to use.
The two below are the most popular of them:

* [Redux](https://github.com/rackt/redux)
* [Reflux](https://github.com/reflux/refluxjs)

Redux is keeping all part of Flux, and more closely to the functional programming,
There is a [guide book](http://rackt.github.io/redux/index.html) to show how to use Redux.

Reflux is be simple, it join the `Action` and `Dispatcher` to one `Reflux Action`

And when we use Reflux, we need to clear that,
Reflux's action is not only a action caller, but also be role as dispatcher.

so when we create an async action, we need to add some middleware to the action, too.

``` js
const actions = {
  getData: createAction({
    asyncResult: true
  })
}

// when action getData called
actions.getData.listen(function () {
  // call API
  api.getData()
    // when success
    .then(this.completed)
    // when failed
    .catch(this.failed)
})
```

Then we can listen the sub-event in store.

``` js
const someStore = createStore({

  init(){
    this.listenTo(actions.getData.completed, this._onGetDataCompleted)
  },

  _onGetDataCompleted(result){
    // do some transform or directly set for result

    // notice store change to components which listen to this store
    this.trigger()
  }
}
```

In this way, we can make Stores as pure role for data storing or data transforming (From DomainModel to ViewModel).
And in Component, it should get the data structured by ViewModel and be rendered without heavy logicals.

Then need to update, call some action, now all things in data flow in cycles.

We don't need to put mixed data all in one, keeping them with single type,
will make Stores easy to maintain. And have to mixed data for some ViewModel, a parent store could be create for merging data.  
