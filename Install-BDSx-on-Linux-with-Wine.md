#### Prerequisites

* Linux OS
* Wine 4.0.3 *Minimum*
* NodeJS
* NPM
* Git
* **BDSx**


## Installation

#### Obtain BDSx

To download BDSx, we need to first decide where we want to have the BDSx directory saved to. For this purpose, we will save BDSx to the Desktop. 

1. Open our terminal and change directory to the directory of our chosen BDSx installation. 

    *Example*

    ```
    $ cd ~/Desktop/bdsx
    ```

    *For the purpose of this walkthrough I will relate to the chosen BDSx Directory as **{bdsxdir}**.*

2. Next we need to download BDSx from the GitHub repository. We will do this via terminal and git.

    ```
    {bdsxdir}: $ git clone https://github.com/bdsx/bdsx.git
    ```

    In our chosen directory for {bdsxdir} we should see another directory named *bdsx* on its own. Open this and we see the following directory structure:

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

3. To run BDSx we need to build the repository. To do this we need to change directory to the core library, *[bdsx]* and the best place to perform this is via terminal.

    ```
    {bdsxdir}/bdsx: $ cd bdsx/
    ```

    From here we need to install the node package `if-tsb` which will compile JS scripts to TS whilst building the overall repo. So within terminal run:

    ```
    {bdsxdir}/bdsx/bdsx: $ npm i if-tsb
    ```

    ***Please Note: Installing the if-tsb package may or may not start the build process.***

    3a. If `if-tsb` did not build and install the remainder of the packages the you will need to perform the following via terminal to build the rest of BDSx. *I personally run the following even if the repo has been fully built.*

    ```
    {bdsxdir}/bdsx/bdsx: $ npm run build
    ```

4. Now the required packages are installed, we can move onto finalising the install. So within terminal we need to escape the current directory to the parent directory:

    ```
    {bdsxdir}/bdsx/bdsx: $ cd ../
    {bdsxdir}/bdsx: $
    ```

    Now we are in the correct directory we can run the shell script to download the BDS installation along with bdsx-core.

    ```
    {bdsxdir}/bdsx: $ ./bdsx.sh
    ```

    We should be asked if we accept the EULA for Minecraft BDS. Press `Y`.

    ```
    BDS Version: 1.16.201.02
    Minecraft End User License Agreement: https://account.mojang.com/terms
    Privacy Policy: https://go.microsoft.com/fwlink/?LinkId=521839
    Would you like to agree it?(Y/n) 
    ```

5. Once the BDS and BDSx Core has downloaded and installed, BDS should start and load the server. If this has started we need to shutdown the server.

    `$ stop` OR `[Ctrl+C]`

#### Wine Setup

Assuming we have the **required** software packages installed, we will need to configure Wine to run the BDS executable *bedrock_server.exe* .

* If the version of Wine is 4.x upto 5.x, then we have to config Wine to operate similar to Windows 7.

```
{bdsxdir}/bdsx: $ winecfg
```

Once we have ran this command a window should pop up. 

![winecfg Popup](https://www.linuxbabe.com/wp-content/uploads/2019/05/wine-configuration-winecfg.png) *Figure 1*

We need to make sure the Windows Version is set to `Windows 7`. Once this is set we can close the window.

* If the version of Wine is 6.x and upwards then we can take advantage of Windows 10's DLLs as these are what Minecraft BDS was compiled to use initially.

```
{bdsxdir}/bdsx: $ winecfg
```

Again we should see a window similar to the above image *Figure 1*, but we need to make sure the Windows Version is set to Windows 10.

#### We are done.

Just like the sub-heading states we are now done. All that is left to do is for us to configure the `server.properties` and get our server running for our friends to join.

### Good Look!