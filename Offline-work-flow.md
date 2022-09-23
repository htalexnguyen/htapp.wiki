## Current approach:

### [RealmJs](https://github.com/realm/realm-js)
- non relational DB, so some related data is stored as JSON string. Example: `Inspection` record has `employerEntried` field which is an array, and it is `stringified` and stored as string.
- doesn't support asynchronous & multi-threading.
- very slow when using debugger
- need to handle the changes with listeners.
### API
- using multiple endpoints to sync changes.
- client needs multiple libraries to handle offline works.

<img width="712" alt="Screen Shot 2022-09-23 at 1 41 16 pm" src="https://user-images.githubusercontent.com/111416992/191888140-cf72a10b-3c96-4fad-9b38-e0ef4a204cf1.png">

## New approach

### [WatermelonDB](https://github.com/Nozbe/WatermelonDB)
- relational DB, same as backend.
- support asynchronous & multi-threading.
- automatically reflex changes with observable HOC
...
- build with [JSI](https://lightrun.com/answers/nozbe-watermelondb---performance-flickering-bisynchronicity---updaterfc) (RN new architecture is using JSI). [Read more about JSC vs JSI ](https://github.com/react-native-community/discussions-and-proposals/issues/91)


### API
- only 2 endpoint needed for mobile.
- no need redux persists, redux offline.
- support multiple types of database
<img width="665" alt="Screen Shot 2022-09-23 at 4 05 21 pm" src="https://user-images.githubusercontent.com/111416992/191900670-e7e445db-396e-47f0-b927-cf56a3b2ca3e.png">

### additional
https://www.youtube.com/watch?v=uFvHURTRLxQ

