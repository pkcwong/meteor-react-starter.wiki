# User Manual

This is a development guide on using Meteor React Starter.

## Table of Contents

- Client
	- [Creating pages](#react-pages)
	- [Creating components](#react-components)
	- [Application state management](#state-management)
	- [Accessing server database](#server-database)
- Server
	- [Creating HTTP APIs](#http-apis)
	- [Creating server DDP methods](#meteor-methods)
	- [Database publication and subscription](#database-publication-and-subscription)

## React Pages

A page is defined as a react component mounted corresponding to a single URL.

The code for the homepage of the [demo app](https://meteor-react-starter.herokuapp.com/) can be found [here](https://github.com/pkcwong/meteor-react-starter/blob/master/client/pages/index-page/index-page.jsx).

A page is a class which extends ```React.Component```.

```Javascript
import React from "react";

class Component extends React.Component {
	render() {
		return (
			<React.Fragment>
				<!-- your code here -->
			</React.Fragment>
		);
	}
}
```

Export your page at the end of the file.

```Javascript
export const IndexPage = Component;
```

Change the variable name ```IndexPage``` to a name matching the file description. The name should be in form of ```SomePage```.

> It is best practice to break a page into many components, or even break a component into smaller components. This significantly reduces code redundancy and bugs.

The page should then be registered to React Router.

```Javascript
import React from 'react';
import { Route, Router, Switch } from 'react-router';
import { createBrowserHistory } from 'history';
import { IndexPage } from "./index-page/index-page";

const history = createBrowserHistory();

export const Navigator = () => {
	return (
		<Router
			history={history}
		>
			<Switch>
				<!-- your code here -->
			</Switch>
		</Router>
	);
};
```

Add an entry in between ```<Switch>``` tags.

```Javascript
export const Navigator = () => {
	return (
		<Router
			history={history}
		>
			<Switch>
				<Route
					exact
					path='/'
					component={IndexPage}
				/>
			</Switch>
		</Router>
	);
};
```

## React Components

A component is a reusable react class which may be used in multiple pages or other components.

The code for the ```UploadComponent``` of the [demo app](https://meteor-react-starter.herokuapp.com/) can be found [here](https://github.com/pkcwong/meteor-react-starter/blob/master/client/components/upload-component/upload-component.jsx).

A component is a class which extends ```React.Component```.

```Javascript
import React from "react";

class Component extends React.Component {
	render() {
		return (
			<React.Fragment>
				<!-- your code here -->
			</React.Fragment>
		);
	}
}
```

Export your component at the end of the file.

```Javascript
export const UploadComponent = Component;
```

Change the variable name ```UploadComponent``` to a name matching the file description. The name should be in form of ```SomeComponent```.

Import the component at the page where it is needed.

```Javascript
import React from "react";
import { UploadComponent } from "../../components/upload-component/upload-component";

class Component extends React.Component {
	render() {
		return (
			<React.Fragment>
				<UploadComponent/>
			</React.Fragment>
		);
	}
}
```
