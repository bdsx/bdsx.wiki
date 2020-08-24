Some events are cancelable.  
If you return `CANCEL` object on event, It will canceled.
```ts
import { chat, CANCEL } from "bdsx";
chat.on(ev=>{
   if (ev.message.startsWith('!'))
   {
      return CANCEL; // it will block chats that start with '!'
   }
});
```