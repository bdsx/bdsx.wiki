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

netevent.before(PacketId.Text).on((ptr, networkIdentifier)=>{ // TextPacket
// getCxxString can read the C++ std::string as the javascript string
    const name = ptr.getCxxString(0x30);
    const message = ptr.getCxxString(0x50);
    console.log(name+': '+message);
});
```
