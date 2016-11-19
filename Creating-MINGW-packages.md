## Recipes
Packages for **mingw32**, **mingw64** and **msys2** environments are built from recipes. A recipe is is file which describe how to build, package and install a given software.

In the simplest form it is a single file called **PKGBUILD** file, which contains metadata for the package, a specification where the source for the given software can be found, and a few lines of code which when executed builds the binary software for the selected environment. For more complex cases it contains also install scripts or a number of patch files which are needed to be applied on the released version of the upstream software in order to be able to compile and work in the given environment.

In the current [MINGW-packages](https://github.com/Alexpux/MINGW-packages) git repository you can find packages only for **mingw32** and **mingw64** environments. For MSYS2 packages you need to visit the [MYS2 repository](https://github.com/Alexpux/MSYS2-packages)

## Porting existing software

## Troubleshooting

## Submitting issues