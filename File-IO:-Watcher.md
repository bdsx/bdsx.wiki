## Deprecated
It's deprecated, Please use node.js instead

##
Watch file modifying

## Watcher
```ts
/**
* Watch directory changes
*/
export class Watcher {
    constructor(path:string, subtree?:boolean);
    setOnCreated(func: (name: string) => void): void;
    setOnDeleted(func: (name: string) => void): void;
    setOnModified(func: (name: string) => void): void;
    setOnRenamed(func: (oldname: string, newname: string) => void): void;
}
```
* Example
```ts
import {Watcher} from 'bdsx';
const watcher = new Watcher(".");
watcher.setOnCreated(name=>console.log(`${name} created`));
watcher.setOnDeleted(name=>console.log(`${name} deleted`));
watcher.setOnModified(name=>console.log(`${name} modified`));
watcher.setOnRenamed(name=>console.log(`${name} renamed`));
```