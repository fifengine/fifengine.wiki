# Modules
## audio
### FIFE::SoundManager
**prock - April 11th, 2013** - `SoundManager` isn't very robust.  Requires some work like:
* sound groups - emitters can be added to groups to allow for modifying a group of sounds at once.  Example of some logical groups are: Background sound effects, foreground effects, music.  Groups could potentially be used for modifying the position of multiple emitters at once.
* emitters should be added to the map so positional sounds can be tracked and updated automatically as opposed to clients needed to track all that information.  Attached to an instance perhaps?
* `SoundClipManager` reuses a lot of code from `ImageManager` for managing shared pointers.  This code should be stripped and made into a template.
* Additional codec support (maybe not required as ogg seems to be working well)
* Information about the currently playing sound should be more readily available and **accurate**.  For example when streaming a sound the current callback isn't always called exactly when the sound completes. 
* Change the callback methodology into the Observer pattern as it is done throughout the rest of the engine.
* Better management of clips when playing the same clip multiple times at the same time OR when the maximum number of clips are playing at once.  OpenAL has some limits here so the manager should determine which sounds it needs to cut short in order to play the requested clip.
* OpenAL errors needs to be handled more gracefully.  Exceptions could be avoided in most cases I would imagine.
* Fade in/out effects could easily be added.  Other effects need to be well thought out.

**prock - April 11th, 2013** - In general the FIFE coding standard is followed there are a few variable alignment issues and maybe some member variable comment issues.

## controller
## eventchannel
### base
### command
### key
### mouse
### sdl
### source
## ext
## gui
### cegui
### fifechan
### hybrid
### librocket
## loaders
### audio
### map
### video
## model
### metamodel
### structures
## pathfinder
## savers
### map
## util
### base
### log
### math
### resource
### structures
### time
**prock - April 11th, 2013** - `Timer` uses the callback pattern.  Could probably change this to the Observer pattern quite easily.  I don't see a real good reason not to use the observer pattern here.
### utf8
## vfs
### dat
### raw
### zip
## video
### fonts
### opengl
### opengle
### sdl
## view
### camera
**helios** - you can produce a nice bug with camera, get the location ref and change the coordinates, the camera will be on the old position until some other updates came up (or you have an attached instance or so)
### renderers
**helios** -  GenericRenderer is a good example... there were segfaults a few xears back... problem was that the RenderNode was not copied, instead the client own it, the good effect was that a client was able to manupluate the location without the need to send a new one