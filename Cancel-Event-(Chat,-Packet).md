Some events are cancelable.  
If you return `CANCEL` object on event, It will be canceled.
```ts
import { MinecraftPacketIds } from "bdsx/bds/packetids";
import { events } from "bdsx/event";
import { CANCEL } from "bdsx/common";

events.packetSend(MinecraftPacketIds.Text).on((pkt)=>{
   if (pkt.message.startsWith('!')) {
      return CANCEL; // it will block chats that start with '!'
   }
});
events.packetRaw(MinecraftPacketIds.CommandRequest).on((ptr, size, ni)=>{
    return CANCEL; // It will ignore all command request
});
```