TODO

I don't use an AMD graphics card so I'm unable to provide instructions. If you do own an AMD card and know the correct steps for your disto, please consider contributing to this Wiki and updating it. All you need is a GitHub account.

In the meantime, if you use Ubuntu, the following [issue](https://github.com/redmcg/wine/issues/5) may provide helpful tips.

**Note**: There are reports of an issue that only exists when using the amdvlk driver, if you use radv the game renders and performs as intended. See [here](https://github.com/ValveSoftware/Proton/issues/150#issuecomment-493482229) for a full report.

### ArchLinux

#### Vega56 
VGA: Advanced Micro Devices, Inc. [AMD/ATI] Vega 10 XL/XT [Radeon RX Vega 56/64] (rev c3)
Kernel driver: amdgpu

``` pacman -Syu xf86-video-amdgpu mesa lib32-mesa vulkan-icd-loader lib32-vulkan-icd-loader vulkan-radeon ```

sources: 

https://wiki.archlinux.org/index.php/Vulkan 

https://wiki.archlinux.org/index.php/Xorg#Driver_installation


