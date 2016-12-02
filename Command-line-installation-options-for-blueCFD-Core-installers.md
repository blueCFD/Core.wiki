# Introduction

This wiki page is aimed towards administrators and advanced users who wish to have automated installation control over the blueCFD-Core installers. The instructions are hard-coded to 2016, but they will remain TODO

The installers for blueCFD-Core are generated using Inno Setup, therefore all other command line options are also available, which are documented on the official website for Inno Setup: [Inno Setup Command Line Parameters](http://www.jrsoftware.org/ishelp/topic_setupcmdline.htm)

Therefore, this wiki page aims to document the details relevant to blueCFD-Core's installers.


# Default options

When using the installer for the first time, it will use the following options by default:
 1. Depending on the permission level of the user running the installer, it will use the respective default installation folder:
   * Users that have administrative powers (not necessarily the _Administrator_ account), it will install at the standard 64-bit location, for example: `C:\Program Files\blueCFD-Core-2016`
   * Normal users can still use the installer, which will install in their own applications path, for example, in `C:\Users\username\AppData\Roaming\blueCFD-Core-2016`, where _username_ is the personal account name.

 2. It will do a full installation.

 3. It will create the start menu for blueCFD-Core 2016, although


# Option for Administrators that want to install for personal use

The blueCFD-Core installer has a hidden feature that allows a user with administrative powers to perform an installation for personal use only. To perform this, launch the installer with the option `/SINGLEUSER=1`, from a Windows command line, for example:
```
blueCFD-Core-2016-1-win64-setup.exe /SINGLEUSER=1
```

This will make the installer not use administrative powers and will install by default on the user's own personal folders, as described in section [Default options](#default-options)


# 