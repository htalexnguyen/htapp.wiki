## Current approach:

### [RealmJs](https://github.com/realm/realm-js)
- non relational DB
- store JSON string as field data
- doesn't support asynchronous & multi-threading
### API
- using multiple endpoints to sync changes.
- client needs multiple libraries to handle offline works.

## New approach

### [WatermelonDB](https://github.com/Nozbe/WatermelonDB)
- relational DB, same as backend.
- support asynchronous & multi-threading

### API
- only 2 endpoint needed for mobile.