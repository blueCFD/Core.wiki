# Description

This wiki page provides information on how to download and build [OLAFOAM](https://github.com/phicau/OLAFOAM) with blueCFD-Core 2016 and 2017.

Topics:
**TODO**


# Setting up matplotlib and PyLab in blueCFD-Core

To install `matplotlib` (and PyLab that comes with it), it's as simple as running the following command in the blueCFD-Core terminal:
```
pacman -S mingw64/mingw-w64-x86_64-python2-matplotlib
```

**HOWEVER**, you will need full write permissions to do this with your blueCFD-Core installation, which is only available if you installed blueCFD-Core for your own personal use, either by:
* having it installed in a folder such as `C:\blueCFD-Core-2016`;
* or if you ran the blueCFD-Core installer from the command line with the additional option `/SINGLEUSER=1`, as explained in the page [Command line installation options for blueCFD Core installers](Command-line-installation-options-for-blueCFD-Core-installers);
* or if you change the security permissions on the default installation folder - e.g. `C:\Program Files\blueCFD-Core-2016`.


# How to download and build OLAFOAM with blueCFD-Core

**TODO**