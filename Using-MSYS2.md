## MSYS2 susbsystems

MSYS2 consists of three subsystems and their corresponding package repositories, **msys2**, **mingw32**, and **mingw64**.

The **msys2** subsystem provides an emulated mostly-POSIX-compliant environment for building software, package management, and shell scripting. These programs live in a virtual single-root filesystem (the root is the MSYS2 installation directory). Some effort is made to have the programs work well with native Windows programs, but it's not seamless.

The **mingw32** and **mingw64** subsystems provide native Windows programs and are the main focus of the project. These programs are built to co-operate well with other Windows programs, independently of the other subsystems. You can use them to build 32-bit and 64-bit binaries

Every subsystem has an associated "shell", which is essentially a set of environment variables that allow the subsystems to co-operate properly. These shells can be invoked using scripts in the MSYS2 installation directory or shortcuts in the Start menu. The scripts set the `MSYSTEM` variable and start a terminal emulator with bash. Bash in turn sources `/etc/profile` which sets the environment depending on the value of `MSYSTEM`.

## Managing packages

We wanted a package management system to provide easy installation of packages, and ported Arch Linux's **Pacman**. This brings many powerful features such as dependency resolution and simple complete system upgrades, as well as providing the build system (`makepkg-mingw`) - which is used to make these packages.

Both 32 and 64-bit are supported.

## Porting existing software

## Troubleshooting

## Submitting issues