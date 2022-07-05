# Example
```ts
import { TextPacket } from "bdsx/bds/packets";
import { bedrockServer } from "bdsx/launcher";

function Broadcast(message: string): void {
    const pkt = TextPacket.allocate();
    pkt.type = TextPacket.Types.Raw;
    pkt.message = message;
    for (const player of bedrockServer.level.getPlayers()) {
        player.sendNetworkPacket(pkt);
    }
    pkt.dispose();
}

```
