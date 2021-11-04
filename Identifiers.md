```ts
# rawtext

{ rawtext: command_1.CommandRawText }

#command

/aaa <string:>

## example

command_2.command.register('aaa', 'bdsx command example').overload((param, origin, output) => {
    console.log(param.rawtext.text);
}, { rawtext: command_1.CommandRawText });

```
```ts

# optional
 
 { first: nativetype_1.int32_t,
 second: [nativetype_1.CxxString, true], }

# command

/bbb <string:> <optional:string>

## example

command_2.command.register('bbb', 'optional param example').overload((param, origin, output) => {
    console.log(`optional param example> origin=${origin.getName()}`);
    console.log(`first: ${param.first}`);
    if (param.second !== undefined)
        console.log(`second: ${param.second}`);
}, {
    first: nativetype_1.int32_t,
    second: [nativetype_1.CxxString, true],
});
```

```ts
# empty parameters

 {}

# command

/ccc 

## example 

command_2.command.register('ccc', 'empty params example').overload((param, origin, output) => {
    console.log(`empty params example> origin=${origin.getName()}`);
}, {});
```

```ts
# relative float

  { x: blockpos_1.RelativeFloat,
    y: blockpos_1.RelativeFloat,
    z: blockpos_1.RelativeFloat, }

# command
/ccc <x> <y> <z>

## example
command_2.command.register('ddd', 'relative float example').overload((param, origin, output) => {
    console.log(`relative float example> origin=${origin.getName()}`);
    console.log(param.x.value, param.x.is_relative);
    console.log(param.y.value, param.y.is_relative);
    console.log(param.z.value, param.z.is_relative);
}, {
    x: blockpos_1.RelativeFloat,
    y: blockpos_1.RelativeFloat,
    z: blockpos_1.RelativeFloat,
});
```

```ts
# boolean

    {
    b: nativetype_1.bool_t,
    }

# command

/fff <boolean:true,false>

## example

command_2.command.register('fff', 'boolean example').overload((param, origin, output) => {
    console.log(`boolean example> origin=${origin.getName()}`);
    console.log(`value: ${param.b}`);
}, {
    b: nativetype_1.bool_t,
});
```

```ts
# json

    {
    json: connreq_1.JsonValue,
    }

# command

/ggg <json:>

# example

command_2.command.register('ggg', 'json example').overload((param, origin, output) => {
    console.log(`json example> origin=${origin.getName()}`);
    console.log(`value: ${JSON.stringify(param.json.value())}`);
}, {
    json: connreq_1.JsonValue,
});
```

```ts
# hook direct

  
# command

/whoaim

# example  
event_1.events.command.on((cmd, origin, ctx) => {
    switch (cmd) {
        case '/whoami':
            if (ctx.origin.isServerCommandOrigin()) {
                console.log('You are the server console');
            }
            else if (ctx.origin.isScriptCommandOrigin()) {
                console.log('You are the script engine');
            }
            else {
                console.log('You are ' + origin);
            }
            break;
        default: return; // process the default command
    }

# def
will test if you do the command on console or ingame
```