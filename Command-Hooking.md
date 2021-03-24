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
```ts
import { CommandRawText } from "bdsx/bds/command";
command.register('echo', 'repeat text').overload((param, origin, output)=>{
    console.log(param.rawtext.text);
}, { rawtext:CommandRawText });
```
