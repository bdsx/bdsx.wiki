```ts
import { netevent, PacketId } from "bdsx";
netevent.after(PacketId.Login).on((ptr, networkIdentifier, packetId)=>{
    const loginInfo = netevent.readLoginPacket(ptr);
    // networkIdentifier has non-printable character, It will breaks standard output
    console.log(`${loginInfo.id}> IP=${loginInfo.ip}, XUID=${loginInfo.xuid}`);
});
```