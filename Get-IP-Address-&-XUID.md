```ts
import { events } from "bdsx/event";
import { MinecraftPacketIds } from 'bdsx/bds/packetids';

events.packetAfter(MinecraftPacketIds.Login).on((packet, networkIdentifier, packetId)=>{
    const ip = networkIdentifier.getAddress();
    if (packet.connreq === null) return; // Wrong client version
    const cert = packet.connreq.getCertificate();
    const xuid = cert.getXuid();
    const username = cert.getId();
    console.log(`Connection: ${username}> IP=${ip}, XUID=${xuid}`);
});
```