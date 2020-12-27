this class is a kind of EventTarget with just one event

### krevent.CapsuledEvent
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

### Example
```ts
import {CapsuledEvent, default as Event} from 'krevent';

const emitter = new Event<(v:number)=>void>();
const listener:CapsuledEvent<(v:number)=>void> = emitter; // It will hide fire method

listener.on(v=>console.log(`the event occured with ${v}`));
emitter.fire(10);

```