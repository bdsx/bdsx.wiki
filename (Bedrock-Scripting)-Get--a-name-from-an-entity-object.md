
```ts
system.listenForEvent(ReceiveFromMinecraftServer.EntityCreated, ev=>{
    const entity = ev.data.entity;
    const nameable = system.getComponent(entity, MinecraftComponent.Nameable);
    if (nameable) {
        console.log(nameable.data.name + ' is created');
        if (entity.__identifier__ == 'minecraft:player') 
            console.log('is player');
    }
});
```
> This is TypeScript example.  
> If you want to use it in JavaScript. You need to replace  
> `ReceiveFromMinecraftServer.EntityCreated` to `"minecraft:entity_created"` and  
> `MinecraftComponent.Nameable` to `"minecraft:nameable"`  