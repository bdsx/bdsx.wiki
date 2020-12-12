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

> This is TypeScript example.
> If you want to use it in JavaScript. You need to replace  
> SendToMinecraftServer.DisplayChat to "minecraft:display_chat_event" and  
> displayChat(message:string) to displayChat(message)
