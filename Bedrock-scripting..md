> Caution!
> The bedrock scripting API will be removed in March 2022.  
> https://www.minecraft.net/en-us/creator/article/removing-the-additional-modding-capabilities-feature

> ⚠️WARNING⚠️ It has already been deleted.

Bedrock scripting is a java script / typescript made by minecraft themselves, it is used in addons, behaviour packs and such. BDSX hooks bedrock scripting so you can use the api anywhere (if you installed bdsx),
here is a code snippet on how to register the scripting system in bdsx. 
```ts
import { event } from "bdsx/event";
let system: IVanillaSystem; // I am not sure about the IVanillaSystem but I am sure it is the one
event.serverOpen.on(() => {
   system = server.registerSystem(0, 0):
});
// you could use it anywhere now! 