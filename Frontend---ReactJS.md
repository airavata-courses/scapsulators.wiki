# [React](https://reactjs.org/) &middot; [![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/facebook/react/blob/main/LICENSE) [![npm version](https://img.shields.io/npm/v/react.svg?style=flat)](https://www.npmjs.com/package/react) [![CircleCI Status](https://circleci.com/gh/facebook/react.svg?style=shield&circle-token=:circle-token)](https://circleci.com/gh/facebook/react) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://reactjs.org/docs/how-to-contribute.html#your-first-pull-request)

React is a JavaScript library for building user interfaces.

* **Declarative:** React makes it painless to create interactive UIs. Design simple views for each state in your application, and React will efficiently update and render just the right components when your data changes. Declarative views make your code more predictable, simpler to understand, and easier to debug.
* **Component-Based:** Build encapsulated components that manage their state, then compose them to make complex UIs. Since component logic is written in JavaScript instead of templates, you can easily pass rich data through your app and keep the state out of the DOM.
* **Learn Once, Write Anywhere:** We don't make assumptions about the rest of your technology stack, so you can develop new features in React without rewriting existing code. React can also render on the server using Node and power mobile apps using [React Native](https://reactnative.dev/).

[Learn how to use React in your project](https://reactjs.org/docs/getting-started.html).

## Functionality/Motivation

<ul>
  <li>This is the viewing surface of the applications, a very user-friendly and easy on the eyes application for the users.</li>
  <li> This is also been dockerized and can be run by the basic start script. The interface has been designed to be as intuitive as possible. </li>
</ul>

## Working

<ul>
<li>The frontend is a reactjs application which uses axios to make API calls for all the services</li>
<li>The UI is divided into 1) Login Landing Page, 2) Sign-Up/ Reset password page, 3) Home Page</li>
  <br> </br>
  <li> The login page is straight forward it calls onto the authentication microservice via the API gateway </li>
  <li> The sign-up page registers new users and authenticates them </li>
  <br> </br>
  <li> The homepage has brief description on the various services and has 2 types of querry outlets, one via the Audit table, a user can simply click on a particular history row and generate a Gif image </li>
   <li> The second mode of querrying is via specific field drop-box and generate the required querry</li>