```ts
# rawtext

{ rawtext: command_1.CommandRawText });

## example

command_2.command.register('aaa', 'bdsx command example').overload((param, origin, output) => {
    console.log(param.rawtext.text);
}, { rawtext: command_1.CommandRawText });

```
```ts

# optional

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
        console.log(`second: ${param.second}`);
```
```ts
# empty parameters

## example 

command_2.command.register('ccc', 'empty params example').overload((param, origin, output) => {
    console.log(`empty params example> origin=${origin.getName()}`);
}, {});