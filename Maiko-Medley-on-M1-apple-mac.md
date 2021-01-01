From Issue #69 Update build files for M1 Mac

The process is similar to others _except_ for the X client libraries. XQuartz has moved on to https://x.org which you can get through MacPorts.

uninstall XQuartz if you ever installed it (Drag icon to trash and empty trash)
```
rm -rf /opt/X11      # you uninstalled, this will only get in your way
install MacPorts (for arm64)
sudo port install xorg   #  You might be able to get away with just "xorg-server"
```
then build maiko normally 
