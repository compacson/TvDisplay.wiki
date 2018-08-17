````
# Autoplay videodirectory
import os, xbmc

# set path to dir you want to play
xbmc.executebuiltin('PlayMedia(\home\osmc\Movies,isdir)')
xbmc.executebuiltin('PlayerControl(repeatall)')
xbmc.executebuiltin('Action(Fullscreen)')

````