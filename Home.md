The goal of this wiki is to give additional information about this add-on.

# General information

This add-on is only compatible with Kodi <= 18 (Leia).
For Kodi Matrix a new approach will be tried out. More information [here](https://forum.kodi.tv/showthread.php?tid=362433).

# Status of the library

All the versions of libtorrent existing in this repository were not tested recently so any feedback is welcome if you use this add-on.

OS|libtorrent version|Status|Comments
:--:|:--:|:--:|:--:
MacOS (darwin)|1.1.11|✅|Tested successfully on MacOS 10.11.6 but may not work on more recent versions.
Linux armv7|1.1.11|✅|Tested successfully on OSMC 2020.11-1. Feedback expected for LibreELEC

If the add-on is not working on your system, the best option is to install or to compile the library on your system and then to use the setting `Use custom path to library`.  
If you would like to compile the library please read the dedicated page (from the right-side menu).

# How the add-on works

When the add-on is listed as a dependency of another add-on, it will be run before this add-on starts.

The add-on will detect automatically the system you are using (unless you disabled this feature in the add-on's settings).  
Then it will download the latest version for this system from the GitHub repository.
Finally the library will be extracted in the folder `xbmcup/script.module.libtorrent` in Kodi's temp folder (`special://temp`) and imported in Kodi's python.