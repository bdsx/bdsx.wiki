
## File IO: Append
```ts
import { NativeFile } from "bdsx";
const file = new NativeFile("output2.txt", NativeFile.WRITE, NativeFile.OPEN_ALWAYS);
file.writeUtf8(-1, `${new Date}> Server Started\n`, () => { });
file.close();
```