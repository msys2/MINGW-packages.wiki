## What is MSYS2?
**MSYS2** is an independent rewrite of MSYS providing a Unix-like environment and command-line interface for Windows making it possible to port software running on POSIX systems (such as Linux, BSD, and Unix systems) to Windows.

The name is a contraction of **Minimal SYStem 2**, and aims to provide support to facilitate using the bash shell, Autotools, revision control systems and the like for building native Windows applications using MinGW-w64 toolchains.

## What is MinGW?

MinGW (Minimalist GNU for Windows), formerly mingw32, is a free and open source software development environment for creating Microsoft Windows applications. It includes among others:
* a port of the GNU Compiler Collection (GCC), 
* GNU Binutils for Windows (assembler, linker, archive manager), 
* a Windows native build of the GNU Project's GNU Debugger, 
* a set of freely distributable Windows specific header files and static import libraries which enable the use of the Windows API,
* and miscellaneous utilities.

MSYS2 is built on MinGW.

## What is a MINGW package?

A MINGW package is similar to any Unix packages containing all software elements distributions of software and data in an archive files. This normally means executable files, shared and static libraries, header files, config files, and man pages. Packages also contain metadata, such as the software's name, description of its purpose, version number, vendor, checksum, and a list of dependencies necessary for the software to run properly. Upon installation, metadata is stored in a local package database.

## Installing MSYS2
You can install MSYS2 form the original [MSYS2 website](http://msys2.github.io/)