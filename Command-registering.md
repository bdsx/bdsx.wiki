### registering command
```ts 

import { ActorWildcardCommandSelector, CommandPermissionLevel } from "bdsx/bds/command"
import { command } from "bdsx/command"

command.register("Name", "description", /* Command permision */ CommandPermissionLevel.Normal).overload((param, origin, output)=> {
    // your codes here :]
},{
    // params here
    // example
    target: ActorWildcardCommandSelector
})

```

### Creating command suggestion

```ts
// example when you do /test it popup with /test yes, /test test etc

const commandFactory = command.register("name", "description", //permissionlevel) 

// here u make the code 
factory.overload((param, origin, output)=>{
    //your code here :]
},{
    // single param 
    test1: command.enum("test1", {"test1": 0}), // idk how the hec it work but u need this ("yes", {"yes": 0}) or it wont work if u just put ("yes") nothing popup

})
factory.overload((param, origin, output)=>{
    //your code here :]
},{
    // multiple param
    test2: command.enum("test2", {"test2": 0}),
    text: CxxString
    // it would look like this /name test2 hello world
})

```

### example 1 getting players coordinate

```ts
import { ActorCommandSelector, CommandPermissionLevel } from "bdsx/bds/command";
import { command } from "bdsx/command";
import { bedrockServer } from "bdsx/launcher";

function sendText(name: string, message: string) {
    //Use TextPacket instead.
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