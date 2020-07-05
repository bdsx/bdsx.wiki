## Deprecated
It's deprecated, Please use node.js instead

### fs
```ts
namespace fs
{
    function writeFileSync(path: string, content: string): Promise<void>;
    function readFileSync(path: string): Promise<string>;
    function writeFile(path: string, content: string): Promise<void>;
    function readFile(path: string): Promise<string>;

    /**
    *  Current working directory
    */
    cwd(): string;

    /**
    *  Change directory
    */
    chdir(dir:string): void;
}
```

### Example
```ts
import {fs} from "bdsx";
fs.writeFileSync("foobar.txt", "data");
console.assert(fs.readFileSync("foobar.txt") === "");
```