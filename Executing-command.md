You can run some commands, and get the result.
# Example
This is a simple example for using command in script.
```js
import { CommandResultType } from "bdsx/commandresult";
import { bedrockServer } from "bdsx/launcher";

const result = bedrockServer.executeCommand("say Hello, BDSX!", CommandResultType.Data);
/**
 * enum CommandResultTypeEnum {
    Mute = 0x00,
    Data = 0x01,
    Output = 0x02,
    OutputAndData = 0x03,
}
 */
console.log(result.data);
/**
 * output: { message: 'Hello, BDSX!', statusCode: 0 }
 */

```
