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
## namespace netevent
```ts
/**
* Maybe you cannot find any documents about the parsed packet structure
* You need to discover it self!
*/
function before<ID extends PacketId>(id:ID):CapsuledEvent<BeforeListener<ID>>;
/**
* Maybe you cannot find any documents about the parsed packet structure
* You need to discover it self!
*/
function after<ID extends PacketId>(id:ID):CapsuledEvent<AfterListener<ID>>;
const close:CapsuledEvent<(networkIdentifier:string)=>void>;
```
## krevent.CapsuledEvent
```ts
/**
 * T: function that returns value or void
 */
interface CapsuledEvent<T> {
    isEmpty(): boolean;
    on(listener: T): void;
    onBefore(listener: T, needle: T): void;
    onAfter(listener: T, needle: T): void;
    remove(listener: T): boolean;
}
```