## setOnErrorListener
```ts
namespace bedrockServer
{
    /**
    * global error listeners
    * if returns CANCEL, then default error printing is disabled
    */
    export const error:CapsuledEvent<(err:Error)=>CANCEL|void>;
}
```
## Example
```ts
bedrockServer.error.on(err=>{
    console.error('ERR: '+ err.message);
    return CANCEL; // remove default error messages
});
```