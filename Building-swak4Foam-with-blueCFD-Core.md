# Description

This wiki page provides information on how to download and build [swak4Foam](http://openfoamwiki.net/index.php/Contrib/swak4Foam) with blueCFD-Core 2016 and 2017.

Topics:
* [Building with blueCFD-Core 2016](#building-with-bluecfd-core-2016)
* [Building with blueCFD-Core 2017](#building-with-bluecfd-core-2017)


# Building with blueCFD-Core 2016

**WARNING**: These instructions were not tested with blueCFD-Core 2016-1, they
were only confirmed to work with blueCFD-Core 2016-2.

Follow these steps to download and build swak4Foam with blueCFD-Core 2016-2:

1. Start the blueCFD-Core terminal.

2. Run the following command, to switch to the default OpenFOAM-assigned user folder:
   ```
   user
   ```

3. Download the source code of our port for swak4Foam by running:
   ```
   git clone https://github.com/blueCFD/swak4Foam-dev.git swak4Foam -b blueCFD-Core-2016
   ```

4. Then go into the downloaded source code folder by running:
   ```
   cd swak4Foam
   ```

5. **Optional:** Turn on Python support in swak4Foam by running:
   ```
   cp swakConfiguration.blueCFD-Core swakConfiguration
   ```

6. **Optional:** Choose to use all cores in your machine to build swak4Foam,
   although it might need a lot of RAM (roughly 2GB per core):
   ```
   wmMC
   ```

5. Build swak4Foam by running:
   ```
   ./Allwmake > log.make 2>&1
   ```

   * It takes around 30 minutes to build with 4 cores on an i5-6600.

   * **Optional:** If you using more than one core are running it again, to
     overcome some _multi-core racing conditions_:
     ```
     ./Allwmake > log.make 2>&1
     ```

6. Run it again, to get a summary of the build:

   ```
   ./Allwmake
   ```

7. If all goes well, it should show the following output:
   ```
   TODO
   ```

   1. If it does not end with this message, then please run:

     ```
     gzip < log.make > log.make.gz
     ```

   2. Then create a new report here: https://github.com/blueCFD/Core/issues - and
     attach the file `log.make.gz` to your report.



# Building with blueCFD-Core 2017

Follow these steps to download and build swak4Foam with blueCFD-Core 2017:

1. Start the blueCFD-Core terminal.

2. Run the following command, to switch to the default OpenFOAM-assigned user folder:
   ```
   user
   ```

3. Download the source code of our port for swak4Foam by running:
   ```
   git clone https://github.com/blueCFD/swak4Foam-dev.git swak4Foam -b blueCFD-Core-2017
   ```

4. Then go into the downloaded source code folder by running:
   ```
   cd swak4Foam
   ```

5. **Optional:** Turn on Python support in swak4Foam by running:
   ```
   cp swakConfiguration.blueCFD-Core swakConfiguration
   ```

6. **Optional:** Choose to use all cores in your machine to build swak4Foam,
   although it might need a lot of RAM (roughly 2 to 4GB per core):
   ```
   wmMC
   ```

7. Build swak4Foam by running:
   ```
   ./Allwmake > log.make 2>&1
   ```

   * It takes around 30 minutes to build with 4 cores on an i5-6600.

   * **Optional:** If you using more than one core are running it again, to
     overcome some _multi-core racing conditions_:
     ```
     ./Allwmake > log.make 2>&1
     ```

6. Run it again, to get a summary of the build:

   ```
   ./Allwmake
   ```

7. If all goes well, it should show the following output:
   ```
   TODO
   ```

   1. If it does not end with this message, then please run:

     ```
     gzip < log.make > log.make.gz
     ```

   2. Then create a new report here: https://github.com/blueCFD/Core/issues - and
     attach the file `log.make.gz` to your report.
