# Code Module Information

This app is using Model-View-Controller pattern,
- **Model**: stores an application data, it's the domain-specific representation of the information on which the application operates. The model is another name for the domain layer. Domain logic adds meaning to raw data (e.g., calculating if today is the user's birthday, or the totals, taxes and shipping charges for shopping cart items).

- **View**: renders Model for a client, View is the HTML page and the code which gathers dynamic data for the page

- **Controller**: updates Model by reacting on client's actions, in other words, Controller processes and responds to events, typically user actions, and invokes changes on the model and perhaps the view.

## app.js

Main application module and setting up a brand new Todo list.

## store.js

- database system of the app. it's used to either creates a new client side storage object , or it will create an empty collection if no collection already exists.
- it also finds, retrieves, updates and saves todo items based on ID given.

## model.js

- Creates a new Model instance and hooks up the storage.js.
- It can read, create, update, remove items of the model.

## template.js

- Creates html template for view.js

## view.js

- View is the HTML page and the code which gathers dynamic data for the page
- event listener registry when the users interact with the page

## helper.js

- It's a library of methods which are used globally, eg. event handler and selector, get elements with CSS selector.

## controller.js

- Takes model and view and acts as the controller between them
- When the event is fired from view.js, it will go through controller.js and bind with model's storage(data base),
and data base will react according so and send the data information through controller.js back to view.js , so that the DOM will be updated. 
