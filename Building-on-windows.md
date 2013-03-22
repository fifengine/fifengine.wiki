This guide will help you build fife on windows using either the mingw or Visual Studio environments.

## Requirements

This is a list of things you must gather before starting.

* [[fife source code|Downloads#source]]
* [[fife development kit|Downloads#fife-development-kit]]
* [Python 2.7 (x86)](http://www.activestate.com/activepython/downloads) - Ensure to download the 32bit version!

## Getting started

1. Extract fife's source to the desired location.  I will use `<fife>` from here on to refer to fife's install location.
2. Extract/Install the fife development kit into `<fife>/build/win32`
3. If you haven't already install Python 2.7

## Building fife with mingw

To make your life easy we have included mingw with the fife development kit.  To build fife simply open a `cmd` prompt and change directory into `<fife>/build/win32/build_environments/scons` and type: `build_engine.bat`.   **NOTE** that you must run build_engine.bat from this directory or it will NOT work.  The compile will take some time so be patient.

## Building fife with Visual Studio

Currently we only support Visual Studio 8 or 9.  If you would like to add support for a newer version of Visual Studio please see our [[help wanted]] page.

To build fife first you must generate the project files.  Open a `cmd` prompt and change directory to `<fife>/build/win32` and type: `update_project_files.bat`  then: `update_swig_files.bat`.

Next open the appropriate project file in Visual Studio.  They are located in `<fife>/build/win32/build_environments/visual_studio_8` and `<fife>/build/win32/build_environments/visual_studio_9`

## Running the demos

Assuming that you have successfully built fife you will be able to browse to one of the demos in  `<fife>/demos/` and double click on the `run.py` file.   Note that this requires python to be associated with .py files in order to work.  You can also start one of the demos using a `cmd` prompt by changing directory one of the demos and typing: `python run.py`.