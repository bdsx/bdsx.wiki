### Prerequisites
***

* Linux OS
* Wine 4.0.3 *Minimum*
* NodeJS
* NPM
* Git
* **BDSx**


## Installation

### Obtain BDSx

To download BDSx, you need to first decide where you want to have the BDSx directory saved to. For this purpose, we will save BDSx to the Desktop. 

1. Open your terminal and change directory to the directory of your chosen BDSx installation. 

    *Example*

    ```
    $ cd ~/Desktop/bdsx
    ```

2. Next we need to download BDSx from the GitHub repository. We will do this via terminal and git.

    ```
    {bdsxdir} $ git clone https://github.com/bdsx/bdsx.git
    ```

    In your chosen directory for {bdsxdir} you should see another directory named *bdsx* on its own. Open this and you should see the following directory structure:

    ``` 
    {bdsxdir}/bdsx
    ├ [bdsx] # Core Library
    ├ [example_and_test]
    ├ [bedrock_server]
    ├ launcher.ts
    ├ index.ts
    ├ bdsx.sh
    └ bdsx.bat
    ```

### Wine Setup

Assuming you have the **required** software packages installed, you will need to configure Wine to run the BDS executable *bedrock_server.exe*.
