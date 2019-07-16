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

## State Management

This project integrates with Redux for application state management. [Codes](https://github.com/pkcwong/meteor-react-starter/tree/master/client/redux) related to Redux are stored under ```/client/redux```.

Redux codes are split into 3 different types:

- actions
- reducers
- sagas

Redux reducers and sagas must be registered to the Redux Store.

Our app can then access Redux states through ```react-redux``` API.

### Action Creators

Action creators are pure functions that returns a dispatchable object, which is a JSON with attributes ```type``` and ```payload```.

An example of a redux action creator, from [AuthAction](https://github.com/pkcwong/meteor-react-starter/blob/master/client/redux/auth/auth-action.js).

```Javascript
static login = (username, password) => {
	return {
		type: AuthAction.LOGIN,
		payload: {
			username: username,
			password: password
		}
	};
};
```

When wrapped in a class, several related redux action creators can be exported as a complete package.

```Javascript
export class AuthAction {

	static LOGIN = "Auth/LOGIN";
	static LOGIN_SUCCESS = "Auth/LOGIN-SUCCESS";
	static LOGOUT = "Auth/LOGOUT";
	static LOGOUT_SUCCESS = "Auth/LOGOUT-SUCCESS";
	static ERROR = "Auth/ERROR";

	static login = (username, password) => {
		return {
			type: AuthAction.LOGIN,
			payload: {
				username: username,
				password: password
			}
		};
	};

	static loginSuccess = () => {
		return {
			type: AuthAction.LOGIN_SUCCESS
		};
	};

	static logout = () => {
		return {
			type: AuthAction.LOGOUT
		};
	};

	static logoutSuccess = () => {
		return {
			type: AuthAction.LOGOUT_SUCCESS
		};
	};

	static error = (code) => {
		const message = {
			400: "Username cannot be empty.",
			403: "Incorrect username or password."
		};
		return {
			type: AuthAction.ERROR,
			payload: {
				message: message[code]
			}
		};
	};

}
```

Check the official Redux [documentation](https://redux.js.org/basics/actions).

### Reducers

Reducers are pure functions that takes an application state and a redux action, and returns a new state. It captures redux dispatch events and produces a new application state, which then triggers a UI re-render.

An example of a redux reducer, from [AuthReducer](https://github.com/pkcwong/meteor-react-starter/blob/master/client/redux/auth/auth-reducer.js).

```Javascript
import { AuthAction } from "./auth-action";

const initialState = {
	error: false,
	message: ""
};

export const AuthReducer = (state = initialState, action) => {
	switch (action.type) {
		case AuthAction.LOGIN_SUCCESS: {
			return {
				...state,
				error: false,
				message: ""
			};
		}
		case AuthAction.LOGOUT_SUCCESS: {
			return {
				...state,
				error: false,
				message: ""
			};
		}
		case AuthAction.ERROR: {
			return {
				...state,
				error: true,
				message: action.payload.message
			};
		}
		default: {
			return state;
		}
	}
};
```

> An ```initialState``` must be included to initialize the application state. A ```default``` clause must be included to ignore non-related redux actions.

Check the official Redux [documentation](https://redux.js.org/basics/reducers).

### Sagas

This project integrates with Redux Saga for side effects handling.

Sagas are generator functions that presents asynchronous side effects in a pseudo synchronous manner.

An example of a redux saga, from [AuthSaga](https://github.com/pkcwong/meteor-react-starter/blob/master/client/redux/auth/auth-saga.js).

```Javascript
import { Meteor } from "meteor/meteor";
import { call, put } from "redux-saga/effects";
import { AuthAction } from "./auth-action";

const login = function* (action) {
	try {
		yield call(() => {
			return new Promise((resolve, reject) => {
				Meteor.loginWithPassword(action.payload.username, action.payload.password, (err) => {
					if (err) {
						reject(err);
						return;
					}
					resolve();
				});
			});
		});
		yield put(AuthAction.loginSuccess());
	} catch (err) {
		yield put(AuthAction.error(err.error));
	}
};
```

Each intermediate step in an asynchronous side effect is called with ```yield```. Asynchronous functions can be handled with redux saga effect ```call```, which takes a function returning a ```Promise```. Redux saga can also dispatch redux actions by calling ```yield put```. Notice we are utilizing ```AuthAction``` from the previous example.

Finally all related sagas should be packaged and exported as a single redux saga.

```Javascript
import { Meteor } from "meteor/meteor";
import { call, put, takeLatest } from "redux-saga/effects";
import { AuthAction } from "./auth-action";

const login = function* (action) {
	try {
		yield call(() => {
			return new Promise((resolve, reject) => {
				Meteor.loginWithPassword(action.payload.username, action.payload.password, (err) => {
					if (err) {
						reject(err);
						return;
					}
					resolve();
				});
			});
		});
		yield put(AuthAction.loginSuccess());
	} catch (err) {
		yield put(AuthAction.error(err.error));
	}
};

const logout = function* () {
	try {
		yield call(() => {
			return new Promise((resolve, reject) => {
				Meteor.logout((err) => {
					if (err) {
						reject(err);
						return;
					}
					resolve();
				});
			});
		});
		yield put(AuthAction.logoutSuccess());
	} catch (err) {
		yield put(AuthAction.error(err.error));
	}
};

export const AuthSaga = function* () {
	yield takeLatest(AuthAction.LOGIN, login);
	yield takeLatest(AuthAction.LOGOUT, logout);
};
```

Redux saga effects ```takeEvery``` and ```takeLatest``` should be used to capture dispatched Redux Actions.

Check the official Redux Saga [documentation](https://redux-saga.js.org/).

### Redux Store

All reducers and sagas must finally be packaged and registered in Redux Store.

```Javascript
import { applyMiddleware, combineReducers, createStore } from "redux";
import createSagaMiddleware from "redux-saga";
import { all, call, fork } from "redux-saga/effects";
import { AuthReducer } from "./auth/auth-reducer";
import { FileUploadReducer } from "./file-upload/file-upload-reducer";
import { FileRemoveReducer } from "./file-remove/file-remove-reducer";
import { LoggerSaga } from "./logger/logger-saga";
import { AuthSaga } from "./auth/auth-saga";
import { FileUploadSaga } from "./file-upload/file-upload-saga";
import { FileRemoveSaga } from "./file-remove/file-remove-saga";

const saga = createSagaMiddleware();

export const store = createStore(combineReducers({
	AuthReducer,
	FileUploadReducer,
	FileRemoveReducer
}), applyMiddleware(saga));

saga.run(function* () {
	yield all([
		call(LoggerSaga),
		...[
			AuthSaga,
			FileUploadSaga,
			FileRemoveSaga
		].map(fork)
	]);
});
```

Check the official Redux [documentation](https://redux.js.org/api/store).

### React Redux

Within any page or component, use the High Order Function ```connect``` to bind redux states to props.

Sample [usage](https://github.com/pkcwong/meteor-react-starter/blob/master/client/pages/index-page/index-page.jsx) of ```react-redux```.

```Javascript
import { connect } from "react-redux";

const Redux = connect((store) => {
	return {
		AuthReducer: {
			status: store.AuthReducer.status,
			message: store.AuthReducer.message
		}
	};
})(Component);

export const IndexPage = Redux;
```

Check the official React Redux [documentation](https://react-redux.js.org/api/connect).
