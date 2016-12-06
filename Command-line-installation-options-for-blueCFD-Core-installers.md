# Introduction

This wiki page is aimed towards administrators and advanced users who wish to have automated installation control over the blueCFD-Core installers. The instructions are hard-coded to the 2016 series, but the majority of the functions should remain the same in 2017, possibly with a few additions.

The installers for blueCFD-Core are generated using Inno Setup, therefore all other command line options are also available, which are documented on the official website for Inno Setup: [Inno Setup Command Line Parameters](http://www.jrsoftware.org/ishelp/topic_setupcmdline.htm)

Therefore, this wiki page aims to document the details relevant to blueCFD-Core's installers.


# Default options

When using the installer for the first time, it will use the following options by default:
 1. Depending on the permission level of the user running the installer, it will use the respective default installation folder:
   * Users that have administrative powers (not necessarily the _Administrator_ account), it will install at the standard 64-bit location, for example: `C:\Program Files\blueCFD-Core-2016`
   * Normal users can still use the installer, which will install in their own applications path, for example, in `C:\Users\username\AppData\Roaming\blueCFD-Core-2016`, where _username_ is the personal account name.

 2. It will do a full installation.

 3. It will create the start menu for blueCFD-Core 2016, although the contents of the menu will be different depending on the Windows version:
   * On Windows 7, it will provide a fully populated menu in Start Menu.
   * On Windows 8 and newer, it will only provide 3 links, where the remaining links are placed in a folder within the blueCFD-Core installation folder.

 4. It has additional 5 check-box options, which are as follows:

     1. `Create icons on the desktop` - this is selected by default on Windows 8 and newer, which it's unselected on Windows 7.

     2. `Add MSys2 terminal to the right-click on any folder in Windows Explorer.` - this selected by default.

     3. `Add Notepad2 to the right-click on any file in Windows Explorer.` - this selected by default.

     4. `Install MS-MPI 7.1 into Windows for global use (recommended)` - this selected by default; even when not selected, the installer will be made available inside the `AddOns` folder within the blueCFD-Core installation folder.

     5. `Enable write permissions in user-related folders within the installation` - this is selected by default.

 5. At the end of the installation, it has 3 additional check boxes, all turned on by default:

     1. `blueCFD-Core Online User Guides` - Open the web-page to the online User Guides page.

     2. `Follow us on Twitter @bluecapept` - Open the web-page for our Twitter feed 

     3. `Follow us on LinkedIn` - Open the web-page for our LinkedIn page 


# Controlling the installation options from the command line

TODO

# Option for Administrators that want to install for personal use

The blueCFD-Core installer has a hidden feature that allows a user with administrative powers to perform an installation for personal use only. To perform this, launch the installer with the option `/SINGLEUSER=1`, from a Windows command line, for example:
```
blueCFD-Core-2016-1-win64-setup.exe /SINGLEUSER=1
```

This will make the installer not use administrative powers and will install by default on the user's own personal folders, as described in section [Default options](#default-options).
