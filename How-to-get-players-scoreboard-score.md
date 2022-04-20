
In BDSX

```ts
import { Actor } from "bdsx/bds/actor";
import { ScoreboardId } from "bdsx/bds/scoreboard";
import { serverInstance } from "bdsx/bds/server";

const level = serverInstance.minecraft.getLevel();
const scoreboard = level.getScoreboard();

function getEntityScore(entity: Actor, objectiveName: string): number | null {
    const objective = scoreboard.getObjective(objectiveName);
    if (objective === null) return null;

    let id: ScoreboardId;
    if (entity.isPlayer()) id = scoreboard.getPlayerScoreboardId(entity);
    else id = scoreboard.getActorScoreboardId(entity);

    return objective.getPlayerScore(id).value;
}
```
