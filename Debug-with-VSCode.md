You can debug Javascript with Visual Studio Code.

First, Need to make `.vscode/launch.json`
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