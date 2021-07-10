to bedrock scripting
- This is a method using the result value of executeCommand
```ts
function getScore(targetName: string, objectives: string, handler = (result: any) => {}) {
    system.executeCommand(`scoreboard players add @a[name="${targetName}",c=1] ${objectives} 0`, result => {
        // @ts-ignore
        let msgs = result.data.statusMessage;
        let msg = String(msgs).split('now');
        let a = String(msg[1]);
        let s = null;
        if (a.includes('-') == true) s = Number(a.replace(/[^0-9  ]/g, '')) - (Number(a.replace(/[^0-9  ]/g, '')) * 2);
        if (a.includes('-') == false) s = Number(a.replace(/[^0-9  ]/g, ''));
        handler(s); //executeCommand has a little delay. so you need to use this
    });
    return;
};
```

to bdsx
```ts
function getScore(target:Actor, objectives:string):null|number{
    let level = serverInstance.minecraft.getLevel();
    if (!(level instanceof Level)) return null;
    let score = level.getScoreboard();
    let obj = score.getObjective(objectives)!;
    if (obj === null) return null;
    let id = score.getPlayerScoreboardId(target);
    return obj.getPlayerScore(id).value;
}
