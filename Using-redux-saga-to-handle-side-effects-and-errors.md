# About redux-saga
- redux-saga is a library that aims to make application side effects (i.e. asynchronous things like data fetching and impure things like accessing the browser cache) easier to manage, more efficient to execute, easy to test, and better at handling failures.

- saga is like a separate thread in your application that's solely responsible for side effects. redux-saga is a redux middleware, which means this thread can be started, paused and cancelled from the main application with normal redux actions, it has access to the full redux application state and it can dispatch redux actions as well.

# Why redux-saga
- handling side effects
- decoupling business logic from UI component.
- actions stay pure

# Redux with redux-saga middleware

<img width="640" alt="Screen Shot 2022-08-29 at 10 51 35 pm" src="https://user-images.githubusercontent.com/111416992/187205330-c5d66e4c-8bd0-48f0-9ccd-fe20899f1509.png">

# configuration

  ```js
  // ...
 import { createStore, applyMiddleware } from 'redux'
 import createSagaMiddleware from 'redux-saga'

 // ...
 import { helloSaga } from './sagas'

 const sagaMiddleware = createSagaMiddleware()
 const store = createStore(
   reducer,
   applyMiddleware(sagaMiddleware)
 )
 sagaMiddleware.run(helloSaga)
  ```
