## Getting Started

This is a simple tutorial on getting started with your first MeteorJS + ReactJS web application.

The course assumes you have basic knowledge in HTML and Javascript.

Setting up your environment following this [guide](https://github.com/pkcwong/meteor-react-starter/blob/master/README.md).

Development environment:
- Ubuntu v18.04
- NodeJS v8.11.2
- MeteorJS v1.7.0.3

You may also use Windows, however the installation of MeteorJS can be really tricky. After installing [Chocolatey](https://chocolatey.org/install), installing MeteorJS took me an hour, and you could have believed that your PC froze.

You should also verify your installation and check your software versions.

```bash
  node --version
  npm --version
  meteor --version
```

## Starter Project Code

You will want to download the starter codes from my repository. You may choose to fork a copy to your account, the easier way. You may also just clone the repository to your local machine and worry about git later.

### Fork a Copy

Navigate to the project repository Github website and look for a "Fork" button on the top right. Click on it to fork a copy of this repository to your account.

![fork](https://github-images.s3.amazonaws.com/help/bootcamp/Bootcamp-Fork.png)

Now clone your repository. Replace ```<YOUR_USERNAME>``` with your own github username.

```bash
  git clone https://github.com/<YOUR_USERNAME>/meteor-react-starter.git
```

### Direct Cloning

Clone the repository.

```bash
  git clone https://github.com/pkcwong/meteor-react-starter.git
```

Remove the "origin" remote.

```bash
  git remote remove origin
```

Should you intend to push your project to a git repository, add your own remote. Replace ```<YOUR_GIT_URL>``` with your git link.

```bash
  git remote add origin <YOUR_GIT_URL>
```

## Building and Deployment

Navigate to the project root directory and install dependencies

```bash
  cd meteor-react-starter
  meteor npm install
```

To start your server, run the following command.

```bash
  meteor
```

To stop your server, simply terminate the process by CTRL+C.

If your server is started, you can navigate to http://localhost:3000, which should show an empty web page.

## Project Structure

Use your favourite IDE to open the project folder. My personal favourite would be [Jetbrains Webstorm](https://www.jetbrains.com/webstorm/).

A MeteorJS project structure looks like this.

- project root
  - client (codes that only run on the client web browser)
  - server (codes that only run on the server)
  - shared (codes that run on both client and server)
  - public (resources available to the client web browser, such as images)

We'll focus on the client side for the first part of the course.

## Client

The folder structure.

- client
  - lib (library files usually belong to UI libraries)
  - components (ReactJS components)
  - screens (the actual web pages)

You should see that "components" directory is empty or even missing in your project, don't worry we'll look into that later.

You should also see a folder named "index-page" under "screens" directory, inside the folder you should see two files ```container.js``` and ```index-page.jsx```.

### Routing

On opening ```container.js``` you should see the following code.

```JavaScript
  import { Meteor } from 'meteor/meteor';
  import { mount } from 'react-mounter';
  import { withTracker } from 'meteor/react-meteor-data';
  import { IndexPage } from "./index-page";

  FlowRouter.route('/', {
  	action: () => {
  		mount(IndexPageContainer, {});
  	}
  });

  export const IndexPageContainer = withTracker(() => {
  	return {
  		Meteor: {
  			collection: {},
  			user: Meteor.user(),
  			userId: Meteor.userId(),
  			status: Meteor.status(),
  			loggingIn: Meteor.loggingIn()
  		}
  	};
  })(IndexPage);
```

The *FlowRouter* is responsible for mapping a URL to one of our *screens*, which we call routing. As you can see currently the web root ```/``` is mapped to the screen ```IndexPageContainer```.

Official documentation for *FlowRouter* [here](https://github.com/kadirahq/flow-router).

> The ```IndexPageContainer``` is actually a wrapper for ```IndexPage```. You may now temporarily assume the root ```/``` is mapped directly to ```IndexPage```. Why we use a container, we shall explain more later.

So when a user visits http://localhost:3000/, the screen ```IndexPage``` will be rendered and displayed.

### Screen

On opening ```index-page.jsx``` you should see the following code.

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

Breakdown of the code:

- import ReactJS
- create a class ```IndexPage```, which is a ReactJS component
- receives props and initialize the component by calling ```super(props)```
- renders the ```IndexPage```

Basically the code translate to: If ```IndexPage``` is to be rendered, display stuff according to the ```render``` function, in our case a ```<div/>```, just for now.

Try replacing the ```<div/>``` with something more interesting, like this.

```JavaScript
  import React from 'react';

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<div>
  				<p>
  					hello world
  				</p>
  			</div>
  		);
  	}

  }
```

Now if you visit http://localhost:3000/, you should see a Hello World message.

More details on ReactJS may be found [here](https://github.com/pkcwong/meteor-react-starter/wiki/ReactJS-Basics).

You may also check the [official ReactJS website](https://reactjs.org/).

### Component

We shall now dive into ReactJS components. Create a directory "components" under "client".

Let's create a todo app where users may view and edit todo tasks. Create a folder "todo-component" under "components", then create a file ```todo-component.jsx```.

Your file structure looks like this.

- client
  - components
    - todo-component
      - ```todo-component.jsx```

Open ```todo-component.jsx``` and write some codes. Here is our starting point.

```JavaScript
  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<ul>
  				<li>
  					learn MeteorJS
  				</li>
  				<li>
  					learn ReactJS
  				</li>
  				<li>
  					learn MongoDB
  				</li>
  			</ul>
  		);
  	}

  }
```

Now go back to ```index-page.jsx``` and make some modifications.

```JavaScript
  import React from 'react';
  import { TodoComponent } from "../../components/todo-component/todo-component";

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<div>
  				<h1>
  					Simple Todo App
  				</h1>
  				<TodoComponent/>
  			</div>
  		);
  	}

  }
```

Notice we added an import statement and put our todo-component into the ```render``` function of ```index-page.jsx```.

Now go ahead to http://localhost:3000/ to see the result. You'll see the header "Simple Todo App" and our hardcoded todo list under it.

- the user visits ```/```
- FlowRouter renders ```IndexPageContainer```
- ```IndexPageContainer``` is just a wrapper for ```IndexPage```
- ```IndexPage``` renders
- ```TodoComponent``` renders as it is a component in ```IndexPage```

#### State

What's good about a todo app when all the data is hardcoded? Lucky ReactJS provides a very convenient way of handling temp data (states).

Let's demonstrate how to initialize temp states.

Modify ```index-page.jsx```.

```JavaScript
  import React from 'react';
  import { TodoComponent } from "../../components/todo-component/todo-component";

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  		this.state = {
  			todo: [
  				"learn English",
  				"learn Cantonese",
  				"learn Bahasa Indonesia"
  			]
  		}
  	}

  	render() {
  		console.log(this.state);
  		return (
  			<div>
  				<h1>
  					Simple Todo App
  				</h1>
  				<TodoComponent/>
  			</div>
  		);
  	}

  }
```

So ```IndexPage``` now stores some temp data. Our state variable ```todo``` now holds an array of Strings, our todo list.

If you open your browser console, you will also see the todo state variable printed out, and you will see the array of todos.

#### Props

Let's send this todo list from ```IndexPage``` to ```TodoComponent```. Modify ```index-page.jsx```.

```JavaScript
  import React from 'react';
  import { TodoComponent } from "../../components/todo-component/todo-component";

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  		this.state = {
  			todo: [
  				"learn English",
  				"learn Cantonese",
  				"learn Bahasa Indonesia"
  			]
  		}
  	}

  	render() {
  		return (
  			<div>
  				<h1>
  					Simple Todo App
  				</h1>
  				<TodoComponent
  					todo={this.state.todo}
  				/>
  			</div>
  		);
  	}

  }
```

That's how we send data to other components, very similar to pure HTML. Let's receive it on the other side. Modify ```todo-component.jsx```.

```JavaScript
  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		console.log("hello from TodoComponent");
  		console.log(this.props.todo);
  		return (
  			<ul>
  				<li>
  					learn MeteorJS
  				</li>
  				<li>
  					learn ReactJS
  				</li>
  				<li>
  					learn MongoDB
  				</li>
  			</ul>
  		);
  	}

  }
```

Nothing much we just added a ```console.log``` statement. Notice this time we use ```this.props``` instead of ```this.state```.

Now on the console you will see "hello from TodoComponent" and our array of todo sent over from ```IndexPage```.

#### Dynamic Rendering

Now let's replace the hardcoded todo-list with our real data.

```JavaScript
  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<ul>
  				{
  					this.props.todo.map((item, index) => {
  						return (
  							<li
  								key={index}
  							>
  								{item}
  							</li>
  						);
  					})
  				}
  			</ul>
  		);
  	}

  }
```

That's some JavaScript. Refresh your browser to see the changes.

And we have it, our todo app dynamically generating new components based on our data.

#### Events and Callbacks

Let's allow users to add new todo items. Add a text input box and a button to ```TodoComponent```.

```JavaScript
  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<ul>
  				{
  					this.props.todo.map((item, index) => {
  						return (
  							<li
  								key={index}
  							>
  								{item}
  							</li>
  						);
  					})
  				}
  				<li>
  					<input/>
  					<button>
  						add
  					</button>
  				</li>
  			</ul>
  		);
  	}

  }
```

Not very useful unless we add a button listener.

```JavaScript
  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<ul>
  				{
  					this.props.todo.map((item, index) => {
  						return (
  							<li
  								key={index}
  							>
  								{item}
  							</li>
  						);
  					})
  				}
  				<li>
  					<input/>
  					<button
  						onClick={() => {
  							console.log($("input").val());
  						}}
  					>
  						add
  					</button>
  				</li>
  			</ul>
  		);
  	}

  }
```

Open ```index-page.jsx``` and add a listener for adding new items.

```JavaScript
  import React from 'react';
  import { TodoComponent } from "../../components/todo-component/todo-component";

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  		this.state = {
  			todo: [
  				"learn English",
  				"learn Cantonese",
  				"learn Bahasa Indonesia"
  			]
  		}
  	}

  	render() {
  		return (
  			<div>
  				<h1>
  					Simple Todo App
  				</h1>
  				<TodoComponent
  					todo={this.state.todo}
  					onAddTodo={(todo) => {
  						let todoArray = this.state.todo;
  						todoArray.push(todo);
  						this.setState({
  							todo: todoArray
  						});
  					}}
  				/>
  			</div>
  		);
  	}

  }
```

Note that we passed a new prop ```onAddTodo```, which is a function that accepts a new todo item. The function when invoked will add a new item to our state variable ```this.state.todo```. The built-in function ```this.setState``` is used to set new states.

Let's invoke it on ```TodoComponent``` side. Modify ```todo-component.jsx```.

```JavaScript
  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<ul>
  				{
  					this.props.todo.map((item, index) => {
  						return (
  							<li
  								key={index}
  							>
  								{item}
  							</li>
  						);
  					})
  				}
  				<li>
  					<input/>
  					<button
  						onClick={() => {
  							this.props.onAddTodo($("input").val());
  							$("input").val("");
  						}}
  					>
  						add
  					</button>
  				</li>
  			</ul>
  		);
  	}

  }
```

Fully functional now, users may add more items into the todo-list.

Implementing the feature of removing todo items will be left as an exercise.

```JavaScript

  /* index-page.jsx */

  import React from 'react';
  import { TodoComponent } from "../../components/todo-component/todo-component";

  export class IndexPage extends React.Component {

  	constructor(props) {
  		super(props);
  		this.state = {
  			todo: [
  				"learn English",
  				"learn Cantonese",
  				"learn Bahasa Indonesia"
  			]
  		}
  	}

  	render() {
  		return (
  			<div>
  				<h1>
  					Simple Todo App
  				</h1>
  				<TodoComponent
  					todo={this.state.todo}
  					onAddTodo={(todo) => {
  						let todoArray = this.state.todo;
  						todoArray.push(todo);
  						this.setState({
  							todo: todoArray
  						});
  					}}
  					onRemoveTodo={(todo) => {
  						let todoArray = this.state.todo;
  						todoArray.splice(todoArray.indexOf(todo), 1);
  						this.setState({
  							todo: todoArray
  						});
  					}}
  				/>
  			</div>
  		);
  	}

  }
```

```JavaScript

  /* todo-component.jsx */

  import React from 'react';

  export class TodoComponent extends React.Component {

  	constructor(props) {
  		super(props);
  	}

  	render() {
  		return (
  			<ul>
  				{
  					this.props.todo.map((item, index) => {
  						return (
  							<li
  								key={index}
  							>
  								{item}
  								<button
  									onClick={() => {
  										this.props.onRemoveTodo(item);
  									}}
  								>
  									remove
  								</button>
  							</li>
  						);
  					})
  				}
  				<li>
  					<input/>
  					<button
  						onClick={() => {
  							this.props.onAddTodo($("input").val());
  							$("input").val("");
  						}}
  					>
  						add
  					</button>
  				</li>
  			</ul>
  		);
  	}

  }
```

That's all for client side, you're a qualified front-end developer.
