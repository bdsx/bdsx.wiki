You can get an entity object from events. and the entity object has an inventory container component.

```ts
function dumpInventory(entity: Player): void {
    const inv = entity.getInventory().container;
    console.log(`[${entity.getNameTag()}'s inventory]`);
    for (const v of inv.getSlots()) {
        console.log(`${v.getName()}(${v.getAmount()})`);
    }
}
```
