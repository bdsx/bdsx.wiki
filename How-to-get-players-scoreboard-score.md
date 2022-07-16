
Example for getting scoreboard informations.

```ts
import { Actor } from "bdsx/bds/actor";
import { ScoreboardId } from "bdsx/bds/scoreboard";
import { bedrockServer } from "bdsx/launcher";

const g_scoreboard = bedrockServer.level.getScoreboard();

function getEntityScore(entity: Actor, objectiveName: string): number | null {
    const objective = g_scoreboard.getObjective(objectiveName);
    if (objective === null) return null;

    let id: ScoreboardId;
    if (entity.isPlayer()) id = g_scoreboard.getPlayerScoreboardId(entity);
    else id = g_scoreboard.getActorScoreboardId(entity);
    const info = objective.getPlayerScore(id);
    return info.valid ? info.value : null;
}
```
