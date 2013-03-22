This guide will help you build fife on various flavors of linux.

## Getting started

As we do not provide a linux development kit you must ensure that all [[dependencies]] are installed properly.  This includes python 2.6+, scons and of course gcc.  Also be sure to grab the [[fife source code|Downloads#source]] package or download the latest source from [[git]].

### Debian based systems

On debian based systems you can grab all dependencies by installing the following packages: 

```
build-essential 
scons 
libsdl1.2-dev 
libboost-dev 
libsdl-ttf2.0-dev 
libsdl-image1.2-dev 
libvorbis-dev 
libalut-dev 
python-dev 
libboost-regex-dev 
libboost-system-dev 
libboost-filesystem-dev 
libboost-test-dev 
swig 
zlib1g-dev 
libxcursor-dev 
libopenal-dev 
libasound2-dev
```

**NOTE** that you will also need to install [fifechan](http://fifengine.github.com/fifechan/) from source until it's available as a debian package.

## Building fife

Once all of the [[dependencies]] have been installed properly change directory to `<fife>` and type `scons`.  For more information on using scons see our [[scons]] wiki page.

## Running the demos

Assuming that you have successfully built fife you will be able to change directory to one of the fife demos located in `<fife>/demos/` and type: `python run.py`.