```ts

function displayChat(message:string) {
    const ev = system.createEventData(SendToMinecraftServer.DisplayChat); // create a event object
    if (ev) {
      ev.data.message = message; // set message
      system.broadcastEvent(SendToMinecraftServer.DisplayChat, ev); // send
    }
}

// displayChat("message");
```
