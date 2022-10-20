# View Vector
In `CommandPositionFloat` parameter in the vanilla command, you can use `^ ^ ^` to set the position relative to the entity's sight.
<br>
Ex) `^ ^ ^3` represents the position of 3 blocks from entity to forward.

To calculate it manually, we should use trigonometry. (`Math.sin`, `Math.cos`, `Math.tan` ... in JS).

But we can use also `Actor.prototype.getViewVector`.
they do the same thing.

## Example
An example below is for placing a block in front of an entity.
```ts
import { Block } from "bdsx/bds/block";
import { BlockPos, Vec3 } from "bdsx/bds/blockpos";
import { events } from "bdsx/event";

events.entitySneak.on((ev) => {
    const viewVec = ev.entity.getViewVector(); // Get viewVector.
    const pos = Vec3.construct(ev.entity.getPosition()); // Copy the instance.

    const distance = 3.0;
    pos.x += viewVec.x * distance;
    pos.y += viewVec.y * distance;
    pos.z += viewVec.z * distance;

    const region = ev.entity.getRegion();
    region.setBlock(BlockPos.create(pos), Block.create("minecraft:wool")!);
});
```