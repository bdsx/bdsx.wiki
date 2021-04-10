This script allows you to teleport actors to the specified coordinates, including between dimensions. 

<br>

The ```teleport()``` function below calls internal BDS functions that are used by the in-game ```/teleport``` command and lets you teleport actors or players between dimensions without any issues. 

<br>

**NOTE**: PDB Parsing is only supported on Windows at the moment and the script below won't work on Linux unless the PDB symbols are cached.

```ts
import { AllocatedPointer, pdb } from "bdsx/core";
import { SYMOPT_UNDNAME } from "bdsx/common";
import { ProcHacker } from "bdsx/prochacker";
import { Actor, DimensionId, RawTypeId, StaticPointer } from "bdsx";
import { Vec3 } from "bdsx/bds/blockpos";

// Open PDB and look for native teleport functions
pdb.setOptions(SYMOPT_UNDNAME);
const procHacker = ProcHacker.load("../pdbcache.ini", [
    "TeleportCommand::computeTarget",
    "TeleportCommand::applyTarget",
]);
pdb.setOptions(0);
pdb.close();

const computeTarget = procHacker.js("TeleportCommand::computeTarget", RawTypeId.Void, null, StaticPointer, Actor, Vec3, Vec3, RawTypeId.Int32);
const applyTarget = procHacker.js("TeleportCommand::applyTarget", RawTypeId.Void, null, Actor, StaticPointer);

// Teleport function
export function teleport(actor: Actor, targetPos: VectorXYZ, dimensionId: DimensionId = DimensionId.Overworld): void {
    const alloc = new AllocatedPointer(0x80);
    const pos = Vec3.create(targetPos.x, targetPos.y, targetPos.z);

    computeTarget(alloc, actor, pos, new Vec3(true), dimensionId);
    applyTarget(actor, alloc);
}
```

Example:
```ts
// Custom TP command
command.register('cteleport', 'Custom teleport command').overload((param, origin) => {
    const actor = origin.getEntity();
    const dimensionId = param.dimensionId ?? DimensionId.Overworld;
    if (!(dimensionId in DimensionId)) return;

    teleport(actor, {x: param.x.value, y: param.y.value, z: param.z.value}, dimensionId); // Teleport function
}, {x: RelativeFloat, y: RelativeFloat, z: RelativeFloat, dimensionId: [int32_t, true]});
```
