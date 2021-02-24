
You can get an entity object from events. and the entity object has an inventory container component.

```ts

function dumpInventory(entity:IEntity)
{
    const inv = system.getComponent(entity, 'minecraft:inventory_container');
    if (inv === null) throw Error(`${entity.id} has not inventory`);
    console.log(`[${entity.id}'s inventory]`);
    for (const v of inv.data)
    {
        console.log(`${v.item}(${v.count})`);
    }
}
```