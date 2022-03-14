In Bedrock Scripting API.<br>
**[The API will be removed. Don't use below code](https://www.minecraft.net/en-us/creator/article/removing-the-additional-modding-capabilities-feature)**
- This is a method using the result value of `executeCommand`
```ts
function getScore(targetName: string, objectives: string, handler = (result: any) => {}) {
    system.executeCommand(`scoreboard players add @a[name="${targetName}",c=1] ${objectives} 0`, result => {
        // @ts-ignore
        let msgs = result.data.statusMessage;
        let msg = String(msgs).split('now');
        let a = String(msg[1]);
        let s = null;
        if (a.includes('-') == true) s = Number(a.replace(/[^0-9  ]/g, '')) - (Number(a.replace(/[^0-9  ]/g, '')) * 2);
        if (a.includes('-') == false) s = Number(a.replace(/[^0-9  ]/g, ''));
        handler(s); //executeCommand has a little delay. so you need to use this
    });
    return;
};
```

<br>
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
