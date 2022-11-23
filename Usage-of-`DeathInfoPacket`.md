# Example
Since 1.19, clients show the cause of death when players die.<br>
we can modify the texts.
```ts
import { MinecraftPacketIds } from "bdsx/bds/packetids";
import { events } from "bdsx/event";

events.packetSend(MinecraftPacketIds.DeathInfo).on((pkt, ni, id) => {
    pkt.info.first = "[%%s] You are dead";
    pkt.info.second.reserve(1);
    pkt.info.second.set(0, "Server");
});
```
![image](https://i.ibb.co/vLwwFNt/BDSX-Wiki-Update-Death-Info-Packet.png)