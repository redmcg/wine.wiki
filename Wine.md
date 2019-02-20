# Pre-requisites
You need:
 - wine-devel 4.2 (or wine-staging 3.21) or higher;
 - winetricks 20181203-next or higher

Note that wine 4.1 introduced a regression and should be avoided.

How to obtain Wine will depend on your distro. For example, Ubuntu can use the apt repositories provided by winehq as described [here](https://wiki.winehq.org/Ubuntu). For Fedora, just install or update your wine packages (dnf install wine) - Fedora 27, 28 and 29 use newest wine staging packages.

Up to date graphics drivers are also required. Please see the corresponding page for instructions for you card:
- [NVidia](https://github.com/redmcg/wine/wiki/NVidia)
- [AMD](https://github.com/redmcg/wine/wiki/AMD)
- [Intel](https://github.com/redmcg/wine/wiki/Intel)

# Install
## Via Steam
In steam, enable Proton for all titles and download Elite Dangerous. The location of the download files is `<steam_install_loc>/steamapps/common/Elite Dangerous`. In the root of this directory is `EDLaunch.exe` which is used to run ED.

## Via Frontier Installer
TODO

# Set-up wine prefix
A 'wine prefix' is like an instance of Windows. It consists of the DLLs and registry settings. It is a best practice to create a new 'wine prefix' per game (to avoid conflicts). So these instructions setup a separate 'wine prefix' for ED. Note that it is possible to setup multiple prefixes and use the one ED install location.

The command to setup your wine prefix is:

`WINEPREFIX=<prefix_loc> winetricks dotnet40 vcrun2015 corefonts dxvk win7`

Note that corefonts is not required for wine-staging. So the command would be, for example:
`WINEPREFIX=~/ED_pfx winetricks dotnet40 vcrun2015 dxvk win7`

TODO - explain each item and why it's needed

# Run
To run ED, change to the directory where EDLaunch.exe is location and run:

`WINEPREFIX=<prefix_loc> wine64 EDLaunch.exe /novr /steam`

The '/steam' parameter is optional, but does fix some glitches that would otherwise take place on the launcher. Note that if you installed outside Steam and a client upgrade is pending, starting with /steam will prevent you to perform the upgrade (and launch the game).