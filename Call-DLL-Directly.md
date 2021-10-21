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
import { VoidPointer } from "bdsx/core";
import { NativeModule } from "bdsx/dll";
import { makefunc } from "bdsx/makefunc";
import { void_t } from "bdsx/nativetype";
const kernel32 = NativeModule.get("Kernel32.dll");
const user32 = NativeModule.load("User32.dll");
const GetConsoleWindow = kernel32.getFunction('GetConsoleWindow', VoidPointer);
const SetWindowText = user32.getFunction('SetWindowTextW', void_t, null, VoidPointer, makefunc.Utf16);
const wnd = GetConsoleWindow();
SetWindowText!(wnd, "BDSX Window!!!");
```