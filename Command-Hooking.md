```ts
import { command } from "bdsx";
command.hook.on((cmd, origin)=>{
    switch (cmd) {
    case '/whoami':
        if (origin === "Server") {
            console.log('You are the server console');
        } else {
            console.log('You are '+origin);  
		}
        break;
    default: return; // process the default command
	}
    return 0; // suppress the command, It will mute 'Unknown command' message.
});
```

### Register commands to the command list  
BDSX can't register commands yet.
