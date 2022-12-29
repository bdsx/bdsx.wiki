Changing MOTD
```ts
import { bedrockServer } from "bdsx/launcher";

bedrockServer.serverInstance.setMotd("New MOTD!");
```
Dynamic MOTD
```ts
import { events } from "bdsx/event";
import { bedrockServer } from "bdsx/launcher";

let i = 0;
const motd = ["Hello", "world", "bye"];

const dynamicMotd = setInterval(() => {
    bedrockServer.serverInstance.setMotd(motd[i]);
    i++;
    if (i === motd.length) {
        i = 0;
    }
}, 1000);
events.serverStop.on(() => {
    clearInterval(dynamicMotd);
});

```