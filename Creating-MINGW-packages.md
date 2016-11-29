## Package recipes
Packages for **mingw32**, **mingw64** and **msys2** environments are built from recipes. A recipe is a file which describe how to build, package and install a given software.

In the simplest form it is a single file called **PKGBUILD** file, which contains metadata for the package, a specification where the source for the given software can be found, and a few lines of code which when executed builds the binary software for the selected environment. For more complex cases it contains also install scripts or a number of patch files which are needed to be applied on the released version of the upstream software in order to be able to compile and work in the given environment.

In the current [MINGW-packages](https://github.com/Alexpux/MINGW-packages) git repository you can find packages only for **mingw32** and **mingw64** environments. For MSYS2 packages you need to visit the [MYS2 repository](https://github.com/Alexpux/MSYS2-packages)

## Before creating a package
First you need to decide for which subsystem (and in which repository) you would like to cretae a new package.

When looking for **msys2** packages or deciding to create a new one, keep in mind that MSYS2 doesn't intend to compete with Cygwin or duplicate their efforts. The set of things that belong to the msys2 subsystem is pretty small:
- essential POSIX stuff: `filesystem`, `msys2-runtime`, ...
- the native toolchain: `gcc`, `binutils`, `gdb`, ...
- supporting programs that are hard to port to Windows: `bash`, `automake`, `make`, ...
- supporting programs, even though they're portable: `mintty`, `winpty`, `python`, `man`, `vim`, `git`, ...
- random, highly useful stuff: `mc`, `ssh`, `rsync`, `lftp`, ...
- dependencies of these packages

In other words, if a program is needed to build native software, but is itself hard to port, it can be made into a **msys2** package. 

Anything else needs to be done as a **mingw64** and **mingw32** package or vetted individually.

## Coding guidelines
When creating a PKGBUILD file, use 2 spaces for each tab:

`expand -t 2 PKGBUILD > PKGBUILD.new; mv PKGBUILD.new PKGBUILD`

When creating a patch file, you can use the following naming convention to name the patch file:

`[###] - [package name and version] - [What package is fixing].patch`

Where

* `[###]` a sequence number, starting from 001
* `[package name and version]`, to which the patch is to be applied 
* `[What package is fixing]` describes what is exactly the patch is fixing. If multiple fixes are included, its OK to omit this part 

## Building packages
### Package creating process
Creating a package follows the following process:

1. Create/port software and compile it in mingw32 or mingw64 subsystem

2. Test the functionality

3. Prepare a PKGBUILD recipe file which describes the compile process and provides metadata to the package

4. Build the package

5. Install the package locally

6. Test the installed package

7. Commit the new package recipe to the MINGW-packages repository

8. Check CI results

### Create/port software and compile it in **mingw32** or **mingw64** subsystem
In order to be able to compile a software or build a package you need to install basic packages, as the MSYS2 install does not contain build tools. 

The core packages groups you need to install if you wish to build from PKGBUILDs are:
- `base-devel` for any building
- `msys2-devel` for building msys2 packages
- `mingw-w64-i686-toolchain` for building mingw32 packages
- `mingw-w64-x86_64-toolchain` for building mingw64 packages

Note that -- contrary to what you might expect -- `base-devel` doesn't contain `gcc` nor `binutils`.

### Creating PKGBUILD file
### Creating patch file(s)
### Build the package

Building the package should be carried out in the **msys** subsystem. `makepkg-mingw` manipulates PATH appropriately for you, and can build for 32 and 64 native software.

The build system part of pacman is called `makepkg` for **msys** and `makepkg-mingw` for **mingw32** and **mingw64**. You execute `makepkg*` from a folder containing, at minimum, a `PKGBUILD` file. Both `makepkg*` and `PKGBUILD` are shell scripts. `PKGBUILD` provides some shell functions, variables and arrays that are used by `makepkg*`. `makepkg-mingw` is a simple wrapper which calls `makepkg` twice, once with specialised environment to do the 32-bit build and once for 64-bit.

To build the package, use the following command:

`makepkg-mingw -sLf`

The `-sLf` passed to `makepkg*` means:

| Flag Name        | Flag description                         |
|------------------|------------------------------------------|
| `-s, --syncdeps` | Install missing dependencies with pacman |
| `-L, --log`      | Log package build process                |
| `-f, --force`    | Overwrite existing package               |


If you want to build just for one architecture (e.g. if you're on 32-bit Windows), you'll need to define `MINGW_INSTALLS` in the environment, with either mingw32 or mingw64 as the value, for example:

`MINGW_INSTALLS=mingw32 makepkg-mingw -sLf`

You could export it from `~/.profile` so you don't need to remember it each time:

`export MINGW_INSTALLS=mingw32`

Note that if you want to contribute, we'd appreciate it if you test your packages on both architectures (32 and 64 bits), which is only possible on a 64-bit Windows system. If you can't do that for some reason, we can test your pull requests on a 64-bit system.

### Inspecting the built package
After a successful build, inspect all the artifacts in the **pkg** subfolder. Make sure here you can find all the files which supposed to be distributed with the binary package, including share and static libraries, configuration files, header files and documentation. 

Pay special attention to the configuration files which were produced during the build, and make sure they are not containing hard coded path elements and pointing to the right location. Typical config files:
* `config` files in the `${prefix}/bin` directory, 
* `PC` files needed for `pkg-config` in the `${prefix}/lib/pkgconfig` directory,
* cmake files in the `${prefix}/lib/cmake` directory, 

### Install the package locally
If you have a package successfully built you can install it using the following pacman command:

`pacman -U [mingw-w64-*-<name of your package>-*-any.pkg.tar.xz]`

### Test the installed package
Always test the instaled package with the test cases or programs which were provided with the software package. Normally for a decent software this can be extensive.


### Submitting changes to upstream projects
In case you had to made changes in order to be able to compile and run properly (and hence created patches), please make sure you are submitting proper patches and PRs to the upstream project, and hence upon next release avoid using patches.

### Testing with CI
### Creating PR to the repository

## Porting existing software packages

## Common issues and their solution

### Path relocation
### Install scripts
### CMAKE style compile
### Autotools style compile

## Example

## Troubleshooting

## Submitting issues