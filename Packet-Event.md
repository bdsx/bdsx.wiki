
There are four listeners for packets.

Receiving packet listener
* `events.packetRaw` - listen serialized packet streams. first phase
* `events.packetBefore` - listen C++ instance packet. it's the listener before processing. there are a few documents. second phase.
* `events.packetAfter`- listen C++ instance packet. it's the listener after processing. third phase.

Sending packet listener
* `events.packetSend` - listen c++ instance packet. not cancelable yet
* `events.packetSendRaw` - listen serialized packet streams. not cancelable yet

packet listeners use [NativePointer](https://github.com/karikera/bdsx/wiki/NativePointer) to access the native buffer.

### Example
```ts

import { MinecraftPacketIds } from "bdsx/bds/packetids";
import { events } from "bdsx/event";

events.packetRaw(MinecraftPacketIds.Login).on((ptr, size) => {
    // Serialized packet buffer, Cancelable
});

events.packetBefore(MinecraftPacketIds.Login).on(ptr => {
    // C++ class packet, Cancelable
});

events.packetAfter(MinecraftPacketIds.Login).on((ptr, networkIdentifier) => {
    // C++ class packet, Non-Cancelable (It's already executed)
    const ip = networkIdentifier.getAddress();
    const cert = ptr.connreq?.cert;
    if (cert === null) return;
    console.log(`${cert.getId()}> IP=${ip}, XUID=${cert.getXuid()}`);
});

```

# Parse packets
## Parse packets from raw packets  
They can be parsed likes `decodePayload` of PMMP  
PMMP Packet Protocols: [https://github.com/pmmp/PocketMine-MP/blob/stable/src/pocketmine/network/mcpe/protocol](https://github.com/pmmp/PocketMine-MP/blob/stable/src/pocketmine/network/mcpe/protocol)  
Stream readers comparation: [https://github.com/karikera/bdsx/wiki/PMMP's-BinaryStream-vs-bdsx's-NativePointer](https://github.com/karikera/bdsx/wiki/PMMP's-BinaryStream-vs-bdsx's-NativePointer)

### Example
```ts
import { MinecraftPacketIds} from 'bdsx';
import { events } from "bdsx/event";

events.packetSendRaw(MinecraftPacketIds.Text).on((ptr, size, networkIdentifier)=>{
    ptr.move(1); // the first byte is the packet id
    console.log(ptr.readUint8()); // type
    console.log(ptr.readUint8()); // needsTranslation 

    console.log(ptr.readVarString()); // sourceName
    console.log(ptr.readVarString()); // message
    console.log(ptr.readVarString()); // xboxUserId
    console.log(ptr.readVarString()); // platformChatId
});
```

## Parse packets from C++ packets.  
There are few documents about C++ packet structure. Maybe you should discover it yourself  
https://github.com/karikera/bdsx/wiki/Structure-of-Cxx-packets  
### Example
```ts
import { MinecraftPacketIds} from 'bdsx';
import { events } from "bdsx/event";

events.packetBefore(MinecraftPacketIds.Text).on((packet, networkIdentifier)=>{ // TextPacket
    const name = packet.name;
    const message = packet.message;
    console.log(name+': '+message);
});
```
