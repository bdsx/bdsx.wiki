## Reference
```ts
namespace events
{
    // ...

    /**
    * global error listeners
    * if returns 'CANCEL', then default error printing is disabled
    */
    export const error = Event.errorHandler;

    export function errorFire(err:unknown):void {
        if (err instanceof Error) {
            err.stack = remapStack(err.stack);
        }
        if (events.error.fire(err) !== CANCEL) {
            console.error(err && ((err as any).stack || err));
        }
    }

    // ...
}
```
## Example
```ts
events.error.on((err) => {
    console.error("ERR: " + err.message);
    return CANCEL; // remove default error messages
});
```