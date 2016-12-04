## Package repositories
The MSYS2 software distribution uses a port of `pacman` from Arch Linux to manage (install, remove and update) binary packages and also to build those packages in the first place.

There are 3 package repositories, **msys2**, **mingw32**, and **mingw64**. 

msys2 software (from the msys2 repository) is software that depends on `msys-2.0.dll` and is very similar to Cygwin software (which is a POSIX emulation layer for Windows). 

Native Windows software (from this project's perspective) is software that doesn't depend on `msys-2.0.dll`, and links dynamically to the highly compatible `msvcrt.dll`.

The source from which **msys2** packages are built is located at [MSYS2 repository](https://github.com/Alexpux/MSYS2-packages ) and the source from which **mingw32** amd **mingw64** packages are built is located at [MINGW repository](https://github.com/Alexpux/MINGW-packages).

## Finding package

If you want to find a specific package in the repository (and that package is may or may not be installed on your machine) you can use the following command:

`pacman -Ss <name or part of the name of the package>`

Example:

`$ pacman -Ss openjp`

    mingw32/mingw-w64-i686-openjpeg 1.5.2-7
        An open source JPEG 2000 codec (mingw-w64)
    mingw32/mingw-w64-i686-openjpeg2 2.1.0-7
        An open source JPEG 2000 codec (mingw-w64)
    mingw64/mingw-w64-x86_64-openjpeg 1.5.2-7
        An open source JPEG 2000 codec (mingw-w64)
    mingw64/mingw-w64-x86_64-openjpeg2 2.1.0-7 [installed]
        An open source JPEG 2000 codec (mingw-w64)

As you can see the `mingw-w64-x86_64-openjpeg2` package is installed, while the `mingw-w64-x86_64-openjpeg` package is **not** installed.

If you would like to search **only** among the packages which has been already installed, use the following command:

`pacman -Qs <name or part of the name of the package>`

## Installing a package

If you wan to install a package, use the following command:

`pacman -S <name or part of the name of the package>`

If the package has dependencies which are not installed, `pacman` will ask you whether you would like to install the dependencies in the first place.

## Installing a specific version of a package

## Listing the content of a package

If you would like to know what has been installed as a part of a specific package use the following command:

`pacman -Ql <name or part of the name of the package>`

## Finding dependencies of a package

## Finding out which package a file belongs to

## Using a package in your project