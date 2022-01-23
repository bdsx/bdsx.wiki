> Caution!  
> The bedrock scripting API will be removed in March 2022.  
> https://www.minecraft.net/en-us/creator/article/removing-the-additional-modding-capabilities-feature

```ts
system.listenForEvent('minecraft:entity_created', ev=>{
    const entity = ev.data.entity;
    const nameable = system.getComponent(entity, 'minecraft:nameable');
    if (nameable) {
        console.log(nameable.data.name + ' is created');
        if (entity.__identifier__ == 'minecraft:player') 
            console.log('is player');
    }
});
```