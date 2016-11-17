## What is MSYS2?
**MSYS2** is an independent rewrite of MSYS providing a Unix-like environment and command-line interface for Windows making it possible to port software running on POSIX systems (such as Linux, BSD, and Unix systems) to Windows.

The name is a contraction of **Minimal SYStem 2**, and aims to provide support to facilitate using the bash shell, Autotools, revision control systems and the like for building native Windows applications using MinGW-w64 toolchains.

## What is MinGW?

MinGW (Minimalist GNU for Windows), formerly mingw32, is a free and open source software development environment for creating Microsoft Windows applications. MSYS2 is based on MinGW.

## What is a MINGW package?

A MINGW package is similar to any Unix packages containing all software elements distributions of software and data in an archive files. This normally means executable files, shared and static libraries, header files, config files, and man pages. Packages also contain metadata, such as the software's name, description of its purpose, version number, vendor, checksum, and a list of dependencies necessary for the software to run properly. Upon installation, metadata is stored in a local package database.

## Managing packages

We wanted a package management system to provide easy installation of packages, and ported Arch Linux's **Pacman**. This brings many powerful features such as dependency resolution and simple complete system upgrades, as well as providing the build system (`makepkg-mingw`) - which is used to make these packages.

Both 32 and 64-bit are supported.

## MSYS2 susbsystems

MSYS2 consists of three subsystems and their corresponding package repositories, **msys2**, **mingw32**, and **mingw64**.

The **msys2** subsystem provides an emulated mostly-POSIX-compliant environment for building software, package management, and shell scripting. These programs live in a virtual single-root filesystem (the root is the MSYS2 installation directory). Some effort is made to have the programs work well with native Windows programs, but it's not seamless.

The **mingw32** and **mingw64** subsystems provide native Windows programs and are the main focus of the project. These programs are built to co-operate well with other Windows programs, independently of the other subsystems. You can use them to build 32-bit and 64-bit binaries

Every subsystem has an associated "shell", which is essentially a set of environment variables that allow the subsystems to co-operate properly. These shells can be invoked using scripts in the MSYS2 installation directory or shortcuts in the Start menu. The scripts set the `MSYSTEM` variable and start a terminal emulator with bash. Bash in turn sources `/etc/profile` which sets the environment depending on the value of `MSYSTEM`.