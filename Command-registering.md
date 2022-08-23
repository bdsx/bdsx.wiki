### example 1
```ts 

import { ActorWildcardCommandSelector, CommandPermissionLevel } from "bdsx/bds/command"
import { command } from "bdsx/command"

command.register("Name", "description" /* Command permision */ CommandPermissionLevel.Normal).overload((param, origin, output)=> {
    // your codes here :]
},{
    // params here
    // example
    target: ActorWildcardCommandSelector,
})

```

### example 2 getting players coordinate

```ts
import { ActorCommandSelector, CommandPermissionLevel } from "bdsx/bds/command";
import { command } from "bdsx/command";
import { bedrockServer } from "bdsx/launcher";

function sendText(name: string, message: string) {
    bedrockServer.executeCommand(`tellraw "${name}" {"rawtext":[{"text":"${message}"}]}`);
}

command.register("coord", "coordinate?", CommandPermissionLevel.Operator).overload(
    (param, origin, output) => {
        // get the target actor/player from param
        const originName = origin.getName();
        for (const actor of param.target.newResults(origin)) {
            // get the actor/player name
            const name = actor.getName();
            const position = actor.getPosition();

            // getting actor/player coordinate z, y, x
            const x = position.x.toFixed();
            const z = position.z.toFixed();
            const y = position.y.toFixed();

            if (origin.isServerCommandOrigin()) {
                console.log(`name: ${name}\nPosition: \nX: ${x.yellow} \nY: ${y.yellow} \nX: ${z.yellow}`);
            } else {
                sendText(originName, `§aname: §e${name}\n§aPosition: \n§aX:§e ${x} \n§aY:§e ${y} \n§aX:§e ${z}`);
            }
        }
    },
    {
        // params
        target: ActorCommandSelector,
    },
);

// this code is not efficient :]

```

### permission levels

```ts
enum CommandPermissionLevel {
    Normal,
    Operator,
    Host,
    Automation,
    Admin,
    Internal,
}
```