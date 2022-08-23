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

    // get the target actor/player from param
    for(const actor of param.target.newResults(origin)){

    // get the actor/player name
    const name = actor.getName();

    // getting actor/player coordinate z, y, x
    const x = actor.getPosition().x.toFixed(); 
    const z = actor.getPosition().z.toFixed(); 
    const y = actor.getPosition().y.toFixed();
        
        if(!origin.getEntity()){
            // console

            // test if user is a player
            if(actor === undefined){
            // if player could'nt find 
                console.error("There No Target")
            }
            else if(actor){
            // output 
                console.log(`name: ${name}\nPosition: \nX: ${x.yellow} \nY: ${y.yellow} \nX: ${z.yellow}`);
            }
            
        }
        if(actor === undefined){
        // ingame

        // if player could'nt find 
            sendtext(origin.getName(), `Theres No Target`)
        }
        else if(actor){
        // output 
        sendtext(origin.getName(), `§aname: §e${name}\n§aPosition: \n§aX:§e ${x} \n§aY:§e ${y} \n§aX:§e ${z}`)
        }

    }
    
},{
    // params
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