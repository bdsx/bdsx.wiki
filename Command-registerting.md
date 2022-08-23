```ts 

### example 1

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

```ts

### permission levels

        // Normal
	// Operator
	// Host
	// Automation
	// Admin
        // Internal

```