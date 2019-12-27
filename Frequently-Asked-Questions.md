**Where can I find (software)?**<br>
Start here: https://github.com/retrogamehandheld/OpenDingux

**How do I report issues?**<br>
Hardware issues would be the responsibility of GameKiddy though a lot of help is available in the Retro Game Handhelds Discord's various GKD350h channels.  Software for the OpenDingux operating systemn and its applications are supported by dozens of individual developers working in a volunteer capacity, each with their own development resources, websites, and GitHubs.

**My SD card doesnt work!**<br>
MicroSD cards greater than 32 GB come formatted with the exFAT file system, you must reformat your card as FAT32 before use. A Windows utility for formatting an SD card as FAT32 can be found here: http://www.ridgecrop.demon.co.uk/guiformat.htm<br>

exFAT support is planned for a future firmware release.

Please note that while ext2 and ext3 are technically functional as SD card filesystems, they are not recommended in most cases due to the relatively high number of I/O operations on the filesystem, which signficiantly shortens the life of the SD card. 

**Can I install IPKs on my device?**<br>
No. An IPK is a package format used by the RetroFW operating system, which is used on other devices such as the LDK and RG-300. The GKD350h's OpenDingux operating system doesn't know what to do with IPK files, and instead uses the OPK package format for software. 

**I plugged my device into my PC and nothing happened?**<br>
The GKD350h doesn't use Mass Storage mode when connected to a PC. There's a method to connect over USB but the simplest method for transferring files is to just use a MicroSD card.

**I heard you can do some cool stuff connected to the PC though!**<br>
Then head on over to [this Wiki page](https://github.com/retrogamehandheld/OpenDingux/wiki/Connecting-from-your-PC) and follow the instructions listed.

**How do I install these OPK files?**<br>
OpenDingux has a package "management" system that's both simple and complex. All "installed" OPKs are stored in /media/data/apps on the device. To install an OPK, simply move it to this folder. To uninstall, delete it or move it out of this folder (I'd suggest moving it somewhere else in case you want to reinstall it again later). Unfortunately there's no way at this time to select an OPK file and have it automatically moved to the apps folder, but it's easy enough to copy off of the SD card to /media/data/apps.