this class is a kind of EventTarget with just one event

### krevent.CapsuledEvent
```ts
/**
 * T: function that returns value or void
 */
interface CapsuledEvent<T> {
    /**
     * return true if there are no connected listeners
     */
    isEmpty():boolean;
    /**
     * add listener
     */
    on(listener:T):void;
    /**
     * add listener at first
     */
    onFirst(listener:T):void;
    /**
     * add listener at last
     */
    onLast(listener:T):void;
    /**
     * add listener before needle
     */
    onBefore(listener:T, needle:T):void;
    /**
     * add listener after needle
     */
    onAfter(listener:T, needle:T):void;
    /**
     * remove added listener
     */
    remove(listener:T):boolean;
}
```

### Example
```ts
import {CapsuledEvent, default as Event} from 'krevent';

const emitter = new Event<(v:number)=>void>();
const listener:CapsuledEvent<(v:number)=>void> = emitter; // It will hide fire method

listener.on(v=>console.log(`the event occured with ${v}`));
emitter.fire(10);

```