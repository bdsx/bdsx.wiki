### Example
```ts
import { MinecraftPacketIds } from "bdsx/bds/packetids";
import { events } from "bdsx/event";

events.packetAfter(MinecraftPacketIds.Login).on((packet, netId, packetId) => {
    const connreq = packet.connreq;
    if (!connreq) return; //WRONG VERSION

    const value = connreq.getJsonValue();
    if (!value) return;

    const model = value.DeviceModel;
    const inputMode = value.CurrentInputMode;
    const capeId = value.CapeId;

    console.log("model:", model);
    console.log("inputMode:", inputMode);
    console.log("capeId:", capeId);
});
```