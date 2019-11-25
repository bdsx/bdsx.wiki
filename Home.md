Welcome to the bdsx wiki!

# JS API Reference
## setOnErrorListener
```ts
/**
* Catch global errors
* if cb returns false, then default error printing is disabled
*/
function setOnErrorListener(cb:(err:Error)=>void|boolean): void;
```