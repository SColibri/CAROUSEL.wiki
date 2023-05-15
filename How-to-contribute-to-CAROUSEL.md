# How to contribute to CAROUSEL

## Project setup
This project was built using cmake and visual studio. I will describe how to setup the project using visual studio.

### Project prerequisites
- CMake: Project is managed using [CMake](https://cmake.org/).
- git: Clone the project using [git](https://git-scm.com/downloads).
- gcc compiler: Use any compiler you like, you can find some options [here](https://www.mingw-w64.org/downloads/).
- sshlib: Networking capabilities require ssh communication (optional only if networking is not needed)

#### gcc compiler using MSYS2
Depending on which tool you have installed, you might want to read the installation instructions for compiling c++ code. For the case of MYSYS2 after installation, we want to add a gcc compiler to the tool set using the MYSYS2 commandline as specified in [this example](https://www.msys2.org/).

```bash
pacman -S mingw-w64-x86_64-gcc
```

### Cloning the project

As usual clone the project using git, and because the project uses submodules don't forget to load them by using the commands:

```git
git submodule init
git submodule update
```

### Visual studio setup
The project uses c++ building tools and wpf; for this select the following options in the visual studio installer:
![image](https://user-images.githubusercontent.com/100162546/197326974-4ae1afac-d483-4ca1-9d97-c61b8bc308fb.png)
![image](https://user-images.githubusercontent.com/100162546/197326990-a0c15921-1004-4c81-b41f-43b899fad10e.png)

And the following individual components are needed for compiling the projects:<br />
![image](https://user-images.githubusercontent.com/100162546/197327055-f50317c6-974f-4d3a-b927-539d3073a130.png)

##### Note
You can use the latest version of Windows 10 SDK, but do not replace it with the Windows 11 SDK, since it does not contain the atl library, and this might cause the compiler to show the error stating that the atl library was not found.

### sshlib
[SSHlib](https://www.libssh.org/), also known as libssh, is a C library that provides SSH client and server functionality. It allows applications to establish SSH connections to remote machines, authenticate users using various authentication methods, and perform secure file transfers and remote execution of programs over SSH.

#### Windows
To install sshlib on windows we have to follow these steps:

|Action|Description|
|||
|Git clone vcpkg|https://github.com/microsoft/vcpkg.git|
|Run bootstrap-vcpkg.sh|Prepares vcpkg for installation|
|Run vcpkg.exe|Use the parameters "integrate install", after running it shoud give an output with a toolchain file path e.g. "-DCMAKE_TOOLCHAIN_FILE="|
|Install sshlib| using the command ```./vcpkg install libssh:x64-windows``` |

You can find more information about vcpkg [here](https://learn.microsoft.com/en-us/vcpkg/).






