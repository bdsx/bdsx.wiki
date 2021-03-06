Changing MOTD
```ts
import { serverInstance } from "bdsx";
serverInstance.minecraft.something.shandler.setMotd("New MOTD!");
```
Dynamic MOTD
```ts
import { serverInstance } from "bdsx";
let i = 0;
const motd = ["Hello", "world", "bye"];
setInterval(() => {
    serverInstance.minecraft.something.shandler.setMotd(motd[i]);
    i++;
    if (i === motd.length -1) {
        i = 0;
    }
});
```