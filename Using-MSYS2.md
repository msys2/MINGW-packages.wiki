## MSYS2 susbsystems

MSYS2 consists of three subsystems and their corresponding package repositories, **msys2**, **mingw32**, and **mingw64**.

The **msys2** subsystem provides an emulated mostly-POSIX-compliant environment for building software, package management, and shell scripting. These programs live in a virtual single-root filesystem (the root is the MSYS2 installation directory). Some effort is made to have the programs work well with native Windows programs, but it's not seamless.

The **mingw32** and **mingw64** subsystems provide native Windows programs and are the main focus of the project. These programs are built to co-operate well with other Windows programs, independently of the other subsystems. You can use them to build 32-bit and 64-bit binaries

Every subsystem has an associated "shell", which is essentially a set of environment variables that allow the subsystems to co-operate properly. These shells can be invoked using scripts in the MSYS2 installation directory or shortcuts in the Start menu. The scripts set the `MSYSTEM` variable and start a terminal emulator with bash. Bash in turn sources `/etc/profile` which sets the environment depending on the value of `MSYSTEM`.

## Handling POSIX conventions

MSYS2 and all its subsystems know how to understand POSIX conventions like paths (`/usr/bin/`, `/etc`) as well as special devices like `/dev/null`, `/dev/clipboard`, etc and many other things. As a result of this interoperability between POSIX conventions and Windows it is possible to use a Unix like path `/home/joe/` and pass it to a Windows program and it will still work.

## Shells

Every subsystem has an associated "shell", which you can find at the Start menu after installing MSYS2. Each "shell" are essentially a set of environment variables that allow the subsystems to co-operate properly. These shells can be invoked using scripts in the MSYS2 installation directory or using the shortcuts in the Windows Start menu. The scripts set the MSYSTEM variable and start a **mintty** terminal emulator with bash. Bash in turn sources `/etc/profile` which sets the environment depending on the value of MSYSTEM

## PATH

For optimal using of the different shells, keep your PATH environment variable clean, and try to remove as many entries from PATH as you can, ideally only leaving something like `C:\Windows\system32`. Mixing in programs from other MSYS2 installations, Cygwin installations or compiler toolchains is not supported and will probably break things in unexpected ways. Do not have these things in PATH when running MSYS2 unless you know exactly what you're doing.

## Virtual filesystem

After you install MSYS2 and start a shell, you will see the following virtual filesystem, located under your installation folder:

The virtual filesystem contains:

| Paths                                             | Contents                        |
| ------------------------------------------------- | ------------------------------- |
| /msys2.exe, /mingw32.exe /mingw64.exe             | shell entry points              |
| /bin, /dev, /opt, /proc, /tmp, /var               | essential POSIX stuff           |
| /home                                             | home directories                |
| /etc, /usr                                        | msys2 subsystem                 |
| /mingw32, /mingw64                                | mingw32 and mingw64 subsystems (after you install packages) |
| /c, /d, ...                                       | mount points for Windows drives |
| /maintenancetool.*, InstallationLog.txt           | MSYS2 installer files           |


## Managing packages

For package management system MSYS2 uses a port of Arch Linux's **pacman**. This brings many powerful features such as dependency resolution and simple complete system upgrades, as well as providing the build system (`makepkg-mingw`) - which is used to make these packages.

Both 32-bit and 64-bit are supported.

For more information how to use pacman see the [pacman - Archwiki](https://wiki.archlinux.org/index.php/pacman)

## Porting existing software

## Troubleshooting

## Submitting issues