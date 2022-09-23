# redux-saga:
- Saga is like a separate thread in your application that's solely responsible for side effects (i.e. asynchronous things like data fetching and impure things like accessing the browser cache or device storage). 

- It uses generator function to handle side effects instead of async/await

```js
function* example() {
    const response = yield fetch(url);
    console.log(response);
}
```

- Redux-saga is a redux middleware, which means this thread can be started, paused and cancelled from the main application with normal redux actions, it has access to the full redux application state and it can dispatch redux actions as well.

- Its core function is to intercept the action sent to the reducer, perform any asynchronous operation that may be present in the action, and present an object to the reducer.

<img width="640" alt="Screen Shot 2022-08-29 at 10 51 35 pm" src="https://user-images.githubusercontent.com/111416992/187205330-c5d66e4c-8bd0-48f0-9ccd-fe20899f1509.png">

- It looks similar to async/await but there are somethings it can do but async/await can't.

# benefits
- split logics and UI
- give ability to cancel promise (async/await can't do)
- many other built-in effects.

- avoid the use of `async componentDidMount()` <br/>
Component can be unmounted before the async task get completed and we will get this
`Warning: Can't call setState (or forceUpdate) on
an unmounted component. This is a no-op, but it
indicates a memory leak in your application.
To fix, cancel all subscriptions and asynchronous
tasks in the componentWillUnmount method.`

_=> It could make our components more readable by taking the fetching data, business logics and only return the necessary data to render._
<br/>
_=> We also improve the app performance by reducing the number of re-render times._

## Some useful effects that async/await can't do:
- The `takeLatest()` effect is an example of something that you can't do with async/await:<br/>
you can't abort an async function once it has started unless the async function errors or returns but redux-saga can!<br/>
Example: <br/>
Search input - live demo.
- The `take()` effect: can stop the current saga task and wait for the next action to continue.
Example: <br/>
Handle future actions - live demo
