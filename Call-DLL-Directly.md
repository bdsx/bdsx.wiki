```ts

/**
 * Load external DLL
 * You can call native functions by name
 */
class NativeModule
{
    /**
     * get NativeModule by name
     * wrapper of GetModuleHandleW
     * @param name return exe module if null 
     */
    get(name:string|null):NativeFunction;

    /**
     * load NativeModule by name
     * wrapper of LoadLibraryW
     */
    load(name:string):NativeFunction;
}

```
* Example
```ts
import { NativeModule } from "bdsx/native";
const kernel32 = NativeModule.get("Kernel32.dll");
const user32 = NativeModule.load("User32.dll");
const GetConsoleWindow = kernel32.getFunction('GetConsoleWindow', VoidPointer);
const SetWindowText = user32.getFunction('SetWindowTextW', RawTypeId.Void, null, VoidPointer, RawTypeId.StringUtf16);
const wnd = GetConsoleWindow();
SetWindowText!(wnd, "BDSX Window!!!");
```