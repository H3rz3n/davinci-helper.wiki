## What version of DaVinci Helper and Fedora are covered by this page ?
This page will cover how DaVinci Helper v2.x.x works on Fedora 40 and Fedora 40-based systems (like Nobara 40).

## How does the "Install missing dependencies" section work ?
Thanks to the Linux community we know that Fedora 40 need the following libraries to be able to correctly run DaVinci Resolve : 
- `libxcrypt-compat`
- `libcurl`
- `libcurl-devel`
- `mesa-libGLU`

This part of the software will check if they are already installed on the system and if they are missing it will it install for you using the default DNF packet manager and downloading it from the Fedora official repository.

## How does the "Launch DaVinci Resolve installer" section work ?
Since Fedora 40, the DaVinci Resolve official installer file `DaVinci_Resolve_1x.x.x_Linux.run` needs to be launched with the flag `SKIP_PACKAGE_CHECK=1`because without it the installer will search if on the system is installed `zlib`.  
  
On Fedora 40 and laters systems zlib is no longer available because was replace by zlib2, that offers the same functionalities, but DaVinci Resolve is not able to recognize the different name and this will produce and error pop-up that stops us from starting the installer.

## How does the "Apply post installation fix" section work ?


## How does the "Check and install GPU drivers" section work ?


## How does the "DaVinci Video Converter" section work ?