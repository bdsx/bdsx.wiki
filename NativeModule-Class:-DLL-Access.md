```ts

/**
 * Load external DLL
 * You can call native functions by name
 */
export class NativeModule
{
    constructor(moduleName:string);
    get(name:string):NativeFunction|null;
}

```
* Example
```ts
import { NativeModule } from "bdsx/native";
const kernel32 = new NativeModule("Kernel32.dll");
const user32 = new NativeModule("User32.dll");
const GetConsoleWindow = kernel32.get("GetConsoleWindow");
const SetWindowText = user32.get("SetWindowTextW");
const wnd = GetConsoleWindow!();
SetWindowText!(wnd, "BDSX Window!!!");
```