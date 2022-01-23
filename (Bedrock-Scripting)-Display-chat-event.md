> Caution!  
> The bedrock scripting API will be removed in March 2022.  
> https://www.minecraft.net/en-us/creator/article/removing-the-additional-modding-capabilities-feature

```ts

function displayChat(message:string) {
    const ev = system.createEventData('minecraft:display_chat_event'); // create a event object
    if (ev) {
      ev.data.message = message; // set message
      system.broadcastEvent('minecraft:display_chat_event', ev); // send
    }
}

// displayChat("message");
```
