## Package repositories
The MSYS2 software distribution uses a port of `pacman` from Arch Linux to manage (install, remove and update) binary packages and also to build those packages in the first place.

There are 3 package repositories, **msys2**, **mingw32**, and **mingw64**. 

msys2 software (from the msys2 repository) is software that depends on `msys-2.0.dll` and is very similar to Cygwin software (which is a POSIX emulation layer for Windows). 

Native Windows software (from this project's perspective) is software that doesn't depend on `msys-2.0.dll`, and links dynamically to the highly compatible `msvcrt.dll`.

The source from which **msys2** packages are built is located at [MSYS2 repository](https://github.com/Alexpux/MSYS2-packages ) and the source from which **mingw32** amd **mingw64** packages are built is located at [MINGW repository](https://github.com/Alexpux/MINGW-packages).

## Finding package

## Installing a package

## Installing a specific version of a package

## Finding dependencies of a package

## Finding out which package a file belongs to

## Using a package in your project