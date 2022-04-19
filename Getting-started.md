How to set up development environment for this project

## Installing docker desktop on windows

### Installing WSL2
- Windows 11 or Windows 10 Version version 2004 (Build 19041) and higher is required
- In powershell run `wsl --install`
   This should enable the VirtualMachinePlatform and the Windows Subsystem for Linux optional components of windows and install the WSL
- To make sure WSL is up to date run `wsl --update`
- We need WLS2 so to check you have the correct version run `wsl --status` and make sure the default version is 2.
- If it isn't, use `wsl --set-default-version 2` to set it to wsl2.
- Install the ubuntu base image with `wsl --install ubuntu`

### Install docker for windows
- Download and run the installer from here: https://docs.docker.com/desktop/windows/install/
- Optionally go through the tutorial once it finished installing.