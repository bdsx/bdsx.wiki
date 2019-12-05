## setOnErrorListener
```ts
/**
* Catch global errors
* if cb returns false, then default error printing is disabled
*/
function setOnErrorListener(cb:(err:Error)=>void|boolean): void;
```
## Example
```ts
setOnErrorListener(err=>{
    console.error('ERR: '+ err.message);
    return false; // remove default error messages
});
```