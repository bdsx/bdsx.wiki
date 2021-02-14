
There are four listeners for packets.

Receiving packet listener
* `netevent.raw` - listen serialized packet streams. first phase
* `netevent.before` - listen C++ instance packet. it's the listener before processing. there are a few documents. second phase.
* `netevent.after`- listen C++ instance packet. it's the listener after processing. third phase.

Sending packet listener
* `netevent.send` - listen c++ instance packet. not cancelable yet
* `netevent.sendRaw` - listen serialized packet streams. not cancelable yet

packet listeners use [NativePointer](https://github.com/karikera/bdsx/wiki/NativePointer) to access the native buffer.

### namespace netevent
```ts
enum PacketId {}
/**
* There is a few documents, https://github.com/karikera/bdsx/wiki/Structure-of-Cxx-packets
*/
function before<ID extends PacketId>(id:ID):CapsuledEvent<BeforeListener<ID>>;
/**
* There is a few documents, https://github.com/karikera/bdsx/wiki/Structure-of-Cxx-packets
*/
function after<ID extends PacketId>(id:ID):CapsuledEvent<AfterListener<ID>>;
const close:CapsuledEvent<(networkIdentifier:NetworkIdentifier)=>void>;
```
### Example
```ts

import { netevent, PacketId } from "bdsx";
netevent.raw(PacketId.Login).on((ptr, size)=>{
    // Serialized packet buffer, Cancelable
});
netevent.before(PacketId.Login).on(ptr=>{
    // C++ class packet, Cancelable
});
netevent.after(PacketId.Login).on((ptr, networkIdentifier) => {
    // C++ class packet, Non-Cancelable(It's already executed)
    const ip = networkIdentifier.getAddress();
    const loginInfo = netevent.readLoginPacket(ptr);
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
// This example is rough, I will fix it soon
import { netevent, PacketId } from 'bdsx';

netevent.raw(PacketId.Text).on((ptr, size, networkIdentifier)=>{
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
import { netevent, PacketId } from 'bdsx';

netevent.before(PacketId.Text).on((packet, networkIdentifier)=>{ // TextPacket
// getCxxString can read the C++ std::string as the javascript string
    const name = packet.name;
    const message = packet.message;
    console.log(name+': '+message);
});
```
