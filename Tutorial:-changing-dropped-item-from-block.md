To change the dropped item of a block, you have to intercept the block destroyed event, set the block to air, then spawn an item there as replacement.
```TS
events.blockDestroy.on((ev) => {
    var reg = ev.player.getRegion();
    var airBlock = Block.create("minecraft:air")!;
    reg.setBlock(ev.blockPos, airBlock);
    var level = ev.player.getLevel();
    var spawner = level.getSpawner();
    spawner.spawnItem(reg, ev.player.getCarriedItem(), Vec3.create(ev.blockPos), 1);
    return CANCEL;
});
```