This guide will help you build fife on various flavors of linux.

## Getting started

You will need:
* [XCode](http://developer.apple.com/tools/xcode/)
* [MacPorts](http://www.macports.org/) - For installing dependencies

Also ensure that all [[dependencies]] are installed properly by either installing them manually or using MacPorts.  Also be sure to grab the [[fife source code|Downloads#source]] package or download the latest source from [[git]].

## Building fife

Once all of the [[dependencies]] have been installed properly change directory to `<fife>` and type `scons`.  For more information on using scons see our [[scons]] wiki page.

## Running the demos

Assuming that you have successfully built fife you will be able to change directory to one of the fife demos located in `<fife>/demos/` and type: `python run.py`.