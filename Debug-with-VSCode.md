You can debug Javascript with Visual Studio Code.

## Settings

BDSX basically kind of node.js.  
You can set `runtimeExecutable` to `bedrock_server.exe`.  
## .vscode/launch.json
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "runtimeExecutable": "[path_to_home]\\.bds\\bedrock_server.exe",
            "cwd": "[path_to_home]\\.bds",
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "timeout": 30000,
            "args": ["${workspaceFolder}"],
            "skipFiles": [
                "<node_internals>/**"
            ]
        }
    ]
}
```

Fill [path_to_home], You can use an environment variable with "${env:var_name}"  
And then, Run it with F5

## After VSCode 1.47.0
ChakraCore does not support `spread in object literals`. but VSCode 1.47.0 will inject a script with `spread in object literals` to node.js.  
You need to disable it.
## .vscode/settings.json
```json
{
    "debug.javascript.usePreview": false
}
```