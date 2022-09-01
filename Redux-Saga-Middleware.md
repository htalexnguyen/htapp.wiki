# About redux-saga:
- Saga is like a separate thread in your application that's solely responsible for side effects (i.e. asynchronous things like data fetching and impure things like accessing the browser cache or device storage). 

- It uses generator function to handle side effect instead of async/await

```js
function* example() {
    const response = yield fetch(url);
    console.log(response);
}
```

- Redux-saga is a redux middleware, which means this thread can be started, paused and cancelled from the main application with normal redux actions, it has access to the full redux application state and it can dispatch redux actions as well.

- Its core function is to intercept the action sent to the reducer, perform any asynchronous operation that may be present in the action, and present an object to the reducer.

<img width="640" alt="Screen Shot 2022-08-29 at 10 51 35 pm" src="https://user-images.githubusercontent.com/111416992/187205330-c5d66e4c-8bd0-48f0-9ccd-fe20899f1509.png">

- It looks similar to async/await but there are somethings it can do but async/await can't

# how can we improve our codebase with redux-saga:

- How we manage the Dashboard's data
<img width="882" alt="Screen Shot 2022-08-31 at 2 50 36 pm" src="https://user-images.githubusercontent.com/111416992/187595278-6b30f0f8-2f4f-47bb-8b52-78f55b5bc82f.png">

- We can use red-saga to re-write the code
```js
//dashboardSaga.ts
import {projectId} from '@selectors';
import DashboardService from '@sevices/dashboard';
import dashboardActions from '@actions/dashboard';

function* fetchDashboardDataWatcher() {
    yield takeLatest(dashboardActions.fetchData(), fetchDashboardData)
}

function* fetchDashboardData() {
    try {
        const state = yield select();
        const projectId = state.projects.selectedProject.id;
        const [siteDiary, inspections, observations] = yield all([
            call(DashboardService.getSiteDiary, id),
            call(DashboardService.getInspections, id),
            call(DashboardService.getObservations, id)
        ]);
        yield put(dashboardActions.saveData({
           siteDiary, 
           inspections, 
           observations
        }))
    }
    catch(ex) {
        yield put(errorHandler(ex))
    }
}

//dashboard.tsx

```js
const DashboardScreen = () => {
    // component only retrieves data for rendering
    // there is no fetching data logic inside component
    const data = useSelector(dashboardData);
    const {siteDiary, inspections, observations} = data;

    useEffect(() => {
        dashboardActions.fetchData();
    }, []);
 
    // easier to handler loading without using state (less variables === less headache!)
    if(!data) {
         return <Loading />
    }

    return (<View>...</View>)
}
```

**We can make our components cleaner and more readable by moving the fetching, business logics into saga tasks. **<br/>
**We also improve the app performance by reducing the number of re-render times. **

## Some useful effects that async/await can't do:
- The `takeLatest()` effect is an example of something that you can't do with async/await:<br/>
you can't abort an async function once it has started unless the async function errors or returns but redux-saga can!<br/>
Example: <br/>
Search input



