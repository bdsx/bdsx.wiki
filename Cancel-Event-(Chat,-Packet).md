Some events are cancelable.  
If you return `CANCEL` object on event, It will be canceled.
```ts
import { chat, CANCEL, netevent, PacketId } from "bdsx";
chat.on(ev=>{
   if (ev.message.startsWith('!'))
   {
      return CANCEL; // it will block chats that start with '!'
   }
});
netevent.raw((ptr, size, ni, packetId)=>{
  if(packetId == PacketId.CommandRequest)
  {
     return CANCEL; // It will ignore all command request
  }
});
```