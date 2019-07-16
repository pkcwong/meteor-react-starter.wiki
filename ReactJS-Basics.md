## Components

In pure HTML, the basic building blocks of a web page are ```<tags>```. In ReactJS, we just somehow call these *components*. A React component also has the form of a ```<tag>```, but with much more funtionalities.

A simple way to creating a new React component as follows.

```JavaScript
  import React from 'react';

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<div/>
  		);
  	}

  }
```

This renders a simple ```<div/>``` when ```<IndexPage/>``` is called.

## Lifecycle

The are three important ReactJS lifecycle worth noting.

The initial mounting lifecycle:

- ```constructor(props)```
- ```render()```
- ```componentDidMount()```

The update lifecycle:

- ```render()```
- ```componentDidUpdate()```

The unmounting lifecycle:

- ```componentWillUnmount()```

These functions are omitted as they are either deprecated or rarely used:

- ```UNSAFE_componentWillMount()```
- ```UNSAFE_componentWillReceiveProps()```
- ```UNSAFE_componentWillUpdate()```
- ```shouldComponentUpdate(nextProps, nextState)```

In object oriented programming sense, the above methods can all be overridden from the parent ```React.Component``` class.

> There are actually no real objects nor classes in JavaScript.

### constructor

The ```constructor``` receives props, initializes state and bind methods. It is strongly recommended to be a pure function.

This is a good opportunity to initial the state, and the only time where you may directly assign the initial value. You must call ```this.setState(state)``` in all other methods.

```JavaScript
  this.state = {
    mystate: "tidak ada"
  };
```

### render

The ```render``` function is a compulsory method in every Component class. The method almost always returns a ReactJS component, however the following return types are also valid.

- React component
- Fragments (read more [here](https://reactjs.org/docs/fragments.html))
- Portals (read more [here](https://reactjs.org/docs/portals.html))
- String
- Number
- Boolean
- null

### componentDidMount

The ```componentDidMount``` function is called at the end of the mounting lifecycle. It is the recommended place to introduce side-effects (impure functions).

- initialize DOM
- network requests such as server calls

Most of the time you will also call ```this.setState(state)``` to set new states based on server data. ReactJS will automatically execute its update lifecycle upon a state or props change.

### componentDidUpdate

The ```componentDidMount``` function is called at the end of an update lifecycle. Similar to ```componentDidMount```, ```componentDidUpdate``` is also a recommended place to introduce side-effects.

You may call ```this.setState(state)``` here, but keep in mind to wrap it in an if-statement to avoid infinite loop.

### componentWillUnmount

The ```componentWillUnmount``` is called before the web page is destroyed. This is an opportunity to clean up resources, such as ```setInterval```.

You should not call ```this.setState(state)``` as it will have no effect.

