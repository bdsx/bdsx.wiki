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

import { ActorWildcardCommandSelector, CommandPermissionLevel } from "bdsx/bds/command"
import { command } from "bdsx/command"
import { sendtext } from "../api";

command.register('coord', 'coordinate?', CommandPermissionLevel.Operator).overload((param, origin, output)=>{
    for(const actor of param.target.newResults(origin)){
    const name = actor.getName();
    const x = actor.getPosition().x.toFixed();
    const z = actor.getPosition().z.toFixed();
    const y = actor.getPosition().y.toFixed();
        
        if(!origin.getEntity()){
            if(actor === undefined){
                console.error("There No Target")
            }
            else if(actor){
                console.log(`name: ${name}\nPosition: \nX: ${x.yellow} \nY: ${y.yellow} \nX: ${z.yellow}`);
            }
            
        }
        if(actor === undefined){
            sendtext(origin.getName(), `Theres No Target`)
        }
        else if(actor){
        sendtext(origin.getName(), `§aname: §e${name}\n§aPosition: \n§aX:§e ${x} \n§aY:§e ${y} \n§aX:§e ${z}`)
        }

    }
    
},{
    target: ActorWildcardCommandSelector,
})

// this code is not efficient :]

```

### permission levels

```ts

// Normal
// Operator
// Host
// Automation
// Admin
// Internal

```