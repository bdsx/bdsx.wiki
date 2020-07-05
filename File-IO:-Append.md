## Deprecated
It's deprecated, Please use node.js instead

##
You can append text to file with [NativeFile](https://github.com/karikera/bdsx/wiki#nativefile)
## File IO: Append
```ts
import { NativeFile } from "bdsx";
const file = new NativeFile("output2.txt", NativeFile.WRITE, NativeFile.OPEN_ALWAYS);
file.writeUtf8(-1, `${new Date}> Server Started\n`, () => { });
file.close();
```