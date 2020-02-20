
### namespace netevent
```ts
enum PacketId {}
/**
* Maybe you cannot find any documents about the parsed packet structure
* You need to discover it self!
*/
function before<ID extends PacketId>(id:ID):CapsuledEvent<BeforeListener<ID>>;
/**
* Maybe you cannot find any documents about the parsed packet structure
* You need to discover it self!
*/
function after<ID extends PacketId>(id:ID):CapsuledEvent<AfterListener<ID>>;
const close:CapsuledEvent<(networkIdentifier:string)=>void>;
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
netevent.after(PacketId.Login).on((ptr, networkIdentifier, packetId, loginInfo) => {
    // C++ class packet, Non-Cancelable(It's already executed)
    const ip = networkIdentifier.getAddress();
    const loginInfo = netevent.readLoginPacket(ptr);
    console.log(`${loginInfo.id}> IP=${ip}, XUID=${loginInfo.xuid}`);
});

```
