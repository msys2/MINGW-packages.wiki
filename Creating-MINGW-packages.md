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

## Porting existing software

### Compiling under mingw subsystem
### Creating PKGBUILD file
### Creating patch file(s)
### Submitting changes to upstream projects
### Inspecting the built package
### Installing the package
### Testing the installed package
### Testing with CI
### Creating PR to the repository

## Common issues and their solution

### Path relocation
### Install scripts
### CMAKE style compile
### Autotools style compile

## Example

## Troubleshooting

## Submitting issues