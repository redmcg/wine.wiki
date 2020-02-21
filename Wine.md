# Pre-requisites
You need:
 - wine-devel 4.2 (or wine-staging 3.21) or higher;
 - winetricks 20190615-next or higher

Note that wine 4.1 introduced a regression and should be avoided.

How to obtain Wine will depend on your distro. For example, Ubuntu can use the apt repositories provided by winehq as described [here](https://wiki.winehq.org/Ubuntu). For Fedora, just install or update your wine packages (dnf install wine) - Fedora 27, 28 and 29 use newest wine staging packages.

Instructions for obtaining winetricks can be found [here](https://github.com/Winetricks/winetricks#installing).

To verify your versions, run:

```
$ wine64 --version
$ winetricks --version
```

Up to date graphics drivers are also required. Please see the corresponding page for instructions for your card:
- [NVidia](https://github.com/redmcg/wine/wiki/NVidia)
- [AMD](https://github.com/redmcg/wine/wiki/AMD)
- [Intel](https://github.com/redmcg/wine/wiki/Intel)

# Install
## Via Steam
In steam, enable Proton for all titles and download Elite Dangerous. The location of the download files is `<steam_install_loc>/steamapps/common/Elite Dangerous`. In the root of this directory is `EDLaunch.exe` which is used to run ED.

## Via Frontier Installer
TODO

For some users (perhaps non-steam linked accounts), The Frontier Installer is still apparently available from the Frontier Store under 'My Account' -> 'My Downloadable Products'.

If you know the rest of the steps (or can correct/confirm any of the above), then please consider contributing to this Wiki and updating it. All you need is a GitHub account.

# Set-up wine prefix
A 'wine prefix' is like an instance of Windows. It consists of the DLLs and registry settings. It is a best practice to create a new 'wine prefix' per game (to avoid conflicts). So these instructions setup a separate 'wine prefix' for ED. Note that it is possible to setup multiple prefixes and use the one ED install location.

The command to setup your wine prefix is:

`WINEPREFIX=<prefix_loc> winetricks dotnet40 vcrun2015 corefonts dxvk win7`

Note that version 1.5 and later of dxvk include d3d9. Version 1.5.4 and earlier, under some configurations, can causes issues rendering the Launcher (see [here](https://github.com/doitsujin/dxvk/issues/1459) for additional details).

If you are using one of the affected versions, it is recommended that you upgrade. Note also that there is a separate rendering issue with dxvk and the launcher that can be resolved by passing the '/steam' parameter to the launcher.

Alternatively you can use Wine's version of d3d9, run:

```
wine64 reg query 'HKCU\Software\Wine\DllOverrides' |
  awk ' /d3d[x9]/ { print $1 } ' |
  xargs -I {} wine64 reg delete 'HKCU\Software\Wine\DllOverrides' /v {} /f
```

Also note that corefonts is not required for wine-staging and vcrun2015 is no longer required for wine version 4.4 and above. So the command (for wine-staging v4.4) would be, for example:

`WINEPREFIX=~/ED_pfx winetricks dotnet40 dxvk win7`

The `WINEPREFIX` portion sets the respective environment value, which is used by wine to know where the WINEPREFIX is.

`dotnet40` is DotNet version 4.0. This is required for the launcher, which uses WPF (a part of the .NET framework).

`vcrun2015` is Visual Studio 2015 Runtime. Without this, ED will launch, but you will get an error message: "Make sure you start the game from the launcher so that you are up to date" in place of the main menu. **Note**: A fix has been made and vcrun2015 should no longer be required from Wine v4.4.

`corefonts` is a number of Microsoft licensed fonts. Only required if you're using wine-devel (wine-staging substitutes these with open source alternatives). Without this, the launcher will crash when you click in the 'Password' text box when logging in at the launcher.

`dxvk` is a DirectX to Vulkan conversion layer. This is optional, but without it, Wine will default to its own DX11 implementation which uses OpenGL instead of Vulkan. But this currently has a number of rendering and performance issues, so dxvk is recommended.

`win7` configures the prefix to act as though it were Windows 7. This is required for the ED Launcher. Without this, you will get an error saying "internal error creating window" when the Launcher loads. Note that this also needs to be at the end of the command, as both `dotnet40` and `vcrun2015` result in the prefix being configured for XP (and the commands are executed in the order presented).

# Run
To run ED, change to the directory where EDLaunch.exe is located and run:

`WINEPREFIX=<prefix_loc> wine64 EDLaunch.exe /novr`

or with DXVK, it is recommended to include the '/steam' parameter:

`WINEPREFIX=<prefix_loc> wine64 EDLaunch.exe /novr /steam`