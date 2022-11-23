# Example

You can set player's skin temporarily with `PlayerSkinPacket`.
You can call a constructor for its field `skin`.

Below is an example that setting a simulated player's skin as your skin. (Or serializing your own skin images, you can put anything)

```ts
import { CommandPermissionLevel } from "bdsx/bds/command";
import { PlayerSkinPacket } from "bdsx/bds/packets";
import { SimulatedPlayer } from "bdsx/bds/player";
import { command } from "bdsx/command";
import { CxxString } from "bdsx/nativetype";

let counter = 0;
command.register("entity-skin", "entity-skin", CommandPermissionLevel.Operator).overload(
    (params, origin, output) => {
        const owner = origin.getEntity();
        if (owner?.isPlayer()) {
            const name = params.name || "Simulated Player " + ++counter;
            const player = SimulatedPlayer.create(name, owner.getPosition(), owner.getDimensionId());
            output.success(`Spawned SimulatedPlayer ${name}`);

            const pkt = PlayerSkinPacket.allocate();
            pkt.uuid = player.getUuid(); // entity's UUID
            pkt.localizedOldSkinName = "";
            pkt.localizedNewSkinName = "";

            const skin = owner.getSkin(); // get player's skin
            pkt.skin.destruct(); // destruct existing object before to construct it to prevent memory leak
            pkt.skin.construct(skin); // construct with player's skin
            owner.sendNetworkPacket(pkt); // now owner can see the entity with set skin
            pkt.dispose();
        }
    },
    { name: [CxxString, true] },
);
```

<img src="https://i.ibb.co/60kZH2j/BDSX-Wiki-Player-Skin-Packet.png" width="700"/>
