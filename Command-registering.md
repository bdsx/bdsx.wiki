### registering command
```ts
import { ActorCommandSelector, CommandPermissionLevel } from "bdsx/bds/command";
import { command } from "bdsx/command";

command.register("Name", "description", /* Command permission */ CommandPermissionLevel.Normal).overload(
    (param, origin, output) => {
        // your codes here :]
    },
    {
        // params here
        // example
        target: ActorCommandSelector,
    },
);
```

### Creating command suggestion

```ts
// example when you do /test it popup with /test yes, /test test etc
import { command } from "bdsx/command";
import { CxxString } from "bdsx/nativetype";

const commandFactory = command.register("name", "description" /** permission level */);

// here u make the code
commandFactory.overload(
    (param, origin, output) => {
        //your code here :]
    },
    {
        // single param
        test1: command.enum("test1", { test1: 0 }), // idk how the hec it work but u need this ("yes", {"yes": 0}) or it wont work if u just put ("yes") nothing popup
    },
);
commandFactory.overload(
    (param, origin, output) => {
        //your code here :]
    },
    {
        // multiple param
        test2: command.enum("test2", { test2: 0 }),
        text: CxxString,
        // it would look like this /name test2 "hello world"
    },
);

```

### example 1 getting players coordinate

```ts
import { ActorCommandSelector, CommandPermissionLevel } from "bdsx/bds/command";
import { command } from "bdsx/command";
import { bedrockServer } from "bdsx/launcher";

function sendTextTo(name: string, message: string): void {
    bedrockServer.executeCommand(`tellraw "${name}" {"rawtext":[{"text":"${message}"}]}`);
}

command.register("coord", "coordinate?", CommandPermissionLevel.Operator).overload(
    (param, origin, output) => {
        // get the target actor/player from param
        const originName = origin.getName();
        for (const actor of param.target.newResults(origin)) {
            // get the actor/player name
            const name = actor.getNameTag();
            const position = actor.getPosition();

            // getting actor/player coordinate z, y, x
            const x = position.x.toFixed();
            const z = position.z.toFixed();
            const y = position.y.toFixed();

            if (origin.isServerCommandOrigin()) {
                console.log(`name: ${name}\nPosition: \nX: ${x.yellow} \nY: ${y.yellow} \nX: ${z.yellow}`);
            } else {
                sendTextTo(originName, `§aname: §e${name}\n§aPosition: \n§aX:§e ${x} \n§aY:§e ${y} \n§aX:§e ${z}`);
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

### Permission Levels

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