
### namespace netevent
```ts
enum PacketId{};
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
netevent.after(PacketId.Login).on((ptr, networkIdentifier, packetId, loginInfo) => {
    const ip = networkIdentifier.getAddress();
    console.log(`${loginInfo.id}> IP=${ip}, XUID=${loginInfo.xuid}`);
});

```
