# Example
```ts
import { events } from "bdsx/event";

events.entityCreated.on((ev) => {
    const entity = ev.entity;
    console.log(`${entity.getNameTag()}(${entity.getIdentifier()}) is created.`);
    if (entity.isPlayer()) console.log("it's a player.");
});
```