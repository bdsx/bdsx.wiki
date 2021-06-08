
There are four listeners for packets.

Receiving packet listener
* `nethook.raw` - listen serialized packet streams. first phase
* `nethook.before` - listen C++ instance packet. it's the listener before processing. there are a few documents. second phase.
* `nethook.after`- listen C++ instance packet. it's the listener after processing. third phase.

Sending packet listener
* `nethook.send` - listen c++ instance packet. not cancelable yet
* `nethook.sendRaw` - listen serialized packet streams. not cancelable yet

packet listeners use [NativePointer](https://github.com/karikera/bdsx/wiki/NativePointer) to access the native buffer.

### Example
```ts

import { nethook, MinecraftPacketIds } from "bdsx";

nethook.raw(MinecraftPacketIds.Login).on((ptr, size) => {
    // Serialized packet buffer, Cancelable
});

nethook.before(MinecraftPacketIds.Login).on(ptr => {
    // C++ class packet, Cancelable
});

nethook.after(MinecraftPacketIds.Login).on((ptr, networkIdentifier) => {
    // C++ class packet, Non-Cancelable (It's already executed)
    const ip = networkIdentifier.getAddress();
    const loginInfo = nethook.readLoginPacket(ptr);
    console.log(`${loginInfo.id}> IP=${ip}, XUID=${loginInfo.xuid}`);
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
// getCxxString can read the C++ std::string as the javascript string
    const name = packet.name;
    const message = packet.message;
    console.log(name+': '+message);
});
```
