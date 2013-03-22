This page is **under construction** but you can still find this information on our old wiki here: http://wiki.fifengine.net/Guides_%26_tutorials

## Supported tools

### Build environments
* [Code::Blocks](http://www.codeblocks.org/)
* [KDevelop](http://www.kdevelop.org/ KDevelop)
* Microsoft Visual Studio [2005](http://msdn.microsoft.com/en-us/library/ms950416.aspx)/[2008](http://msdn.microsoft.com/en-us/library/aa187919.aspx)
* [Scons](http://www.scons.org/) >= 1.2

### Compilers
* [g++](http://gcc.gnu.org/)
* [mingw](http://www.mingw.org/)
* Microsoft Visual Studio [2005](http://msdn.microsoft.com/en-us/library/ms950416.aspx)/[2008](http://msdn.microsoft.com/en-us/library/aa187919.aspx)

## Dependencies

These are all the dependencies that need to be installed to build FIFE from source.

### Frameworks
* [SDL](http://www.libsdl.org/download-1.2.php) >= 1.2.8
* [SDL_ttf](http://www.libsdl.org/projects/SDL_ttf/) >= 2.0
* [SDL_image](http://www.libsdl.org/projects/SDL_image/)  - **NOTE** there have been issues using SDL_image version 1.2.9.  Please use latest version!  See issue [#410](https://github.com/fifengine/fifengine/issues/410)
* [boost](http://www.boost.org) >= 1.33.1

### Sound libraries
* libvorbis
* libvorbisfile
* libogg
* OpenAL

### Graphics/GUI libraries
* [fifechan](http://fifengine.github.com/fifechan/) >= 0.1.0 
* [opengl](http://www.opengl.org/) >= 1.3 **_optional_** for OpenGL support
* [Qt4](http://qt-project.org/) **_optional_** for building Atlas Creator tool

### Scripting-related libraries
* [swig](http://www.swig.org/) >= 1.3.40
* [python](http://www.python.org/) >= 2.6

### Compression libraries
* [zlib](http://www.zlib.net/) >= 1.2

### Linux specific
* Xcursor

## Using scons

