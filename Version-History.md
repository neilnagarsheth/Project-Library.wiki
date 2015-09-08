# Version History #

_9/8/2015_

UI Overhaul with new features

* UI is split into thirds
  * Top portion holds the "add a game" button and will eventually hold the search bar
  * Middle part is where the gallery of games are held
    * Running a game is now done by double clicking its portrait
  * Bottom displays the game info, as well as a button to change its cover-art 
* Added a seperate form for adding games
* Ability to add cover-art, and will auto-resize to fit the custom game objects on the gallery
* Changed methods of fetching files, so now only the correct file can be selected 


_8/25/2015_

Program reached its minimal viable product and was pushed out to Github.

* Ability to add a game executable to the library
* Auto-save library when a new game is added
* Uses minimal error checking to see if a program is an executable, before it is added.
* Ability to run the game once added to library
* Can view information about the game, such as the executable name, path, and size.