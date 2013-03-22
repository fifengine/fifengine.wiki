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

### Build Targets
* **fife-shared** - Creates a shared library (.so on Linux and .dll on Windows).  This build target is not supported yet and should not be used
* **fife-static** - Creates a static library (.a on Linux and .lib on Windows).  This build target is not supported yet and should not be used
* **fife-python** - Generates the swig wrappers and creates a python library.  This is the **default build target**
* **fife-swig** - Generates the swig wrappers
* **fife** - This is an alias that build fife-shared, fife-static, fife-python and fife-swig
* **projects** - Creates all the project files (code-blocks windows, code-blocks linux, msvc, msvc9)
* **ext** - **(LINUX ONLY)** Builds guichan in the `<FIFE>/ext` directory.
* **docs** - Builds the doxygen documents (requires doxygen to be installed)

### Install Targets

NOTE: None of these targets install the demos or tools!

* **install-shared** - Copies the shared library to the default location (`c:\fife\lib` on Windows, `/usr/local/lib` on linux and darwin)
* **install-static** - Copies the static library to the default location (`c:\fife\lib` on Windows, `/usr/local/lib` on linux and darwin)
* **install-python** - Copies the python library, fife.py and the FIFE extensions to the users Python site-packages directory.  NOTE: installs to the version of Python that scons was called with)
* **install-dev** - Copies the shared, static and FIFE header files to the default install locations
* **install-all** - This is an alias that calls install-shared, install-static, install-python and install-dev

### Environment Variables

* **SWIG** - Set this environment variable to the swig executable you wish to use (if you do not wish to use the one found in PATH)
* **CXXFLAGS** - If this is set it will override the default CXXFLAGS specified in SConstruct.

### Other Options

* **--enable-debug** - Builds the debug version of the binaries
* **--disable-opengl** - Disable OpenGL support
* **--disable-zip** - Disable ZIP archive support
* **--disable-log** - Disable engine logging support
* **--enable-rend-camzone** - Enables camera zone renderer
* **--enable-rend-grid** - Enables camera grid renderer
* **--enable-profile** - Build with profiling information
* **--prefix=DIR** - installation prefix
* **--python-prefix=DIR** - Python module installation prefix
* **--lib-dir=DIR** - Specifies where to install the static and shared fife lib, this is appended to prefix
* **DESTDIR=DIR** - This is prepended to prefix and python-prefix
* **CXXFLAGS=FLAGS** - If this is set it will override the default CXXFLAGS specified in SConstruct.

### Cleaning

To clean a release build:
  `scons -c`

To clean a debug build:
  `scons -c --enable-debug`

To do a "distclean" and remove the scons cache and other misc scons files type:
  `scons -c distclean`

### Example Usage

Build the release python binaries with logging disabled and install them (along with the extensions) to `/destdir/python/fife`:
  `scons DESTDIR=/destdir --python-prefix=/python --disable-log install-python`
