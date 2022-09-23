## Current approach:

### [RealmJs](https://github.com/realm/realm-js)
- non relational DB, so some related data is stored as JSON string. Example: `Inspection` record has `employerEntried` field which is an array, and it is `stringified` and stored as string.
- doesn't support asynchronous & multi-threading.
- very slow when using debugger
### API
- using multiple endpoints to sync changes.
- client needs multiple libraries to handle offline works.

<img width="712" alt="Screen Shot 2022-09-23 at 1 41 16 pm" src="https://user-images.githubusercontent.com/111416992/191888140-cf72a10b-3c96-4fad-9b38-e0ef4a204cf1.png">

## New approach

### [WatermelonDB](https://github.com/Nozbe/WatermelonDB)
- relational DB, same as backend.
- support asynchronous & multi-threading

### API
- only 2 endpoint needed for mobile.
- no need redux persists, redux offline

<img width="790" alt="Screen Shot 2022-09-23 at 3 21 26 pm" src="https://user-images.githubusercontent.com/111416992/191896541-1748c161-7210-439b-bc18-8bc459647496.png">



