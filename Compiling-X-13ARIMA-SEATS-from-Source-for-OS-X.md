
**This does not work with the latest build of X-13 (1.1 B19), but it still works with the older build (1.1 B9) (tested on April 27, 2015)**

This is a step-by-step guide on how to compile the HTML version of
X-13 for OS-X, using gfortran. It has been tested on *Mavericks* and *Yosemite*, but
may also work with older versions of OS-X. Parts of this post have been
borrowed from [askubuntu](http://askubuntu.com/questions/444354/how-do-i-install-x13-arima-seats-for-rstudio-from-source).

1. Install the latest version of gfortran from [here](http://coudert.name). **(links updated on April 27, 2015)**

   (If you see the `gfortran.pkg can't be opened because it is from an unidentified developer` error, go to `System Preferences` and lower your security settings: `Security & Privacy > General > Allow apps downloaded from: Anywhere`)

2. Download the source code package `x13assrc_V1.1_B9.tar.gz` from the [Census website](http://www.census.gov/srd/www/x13as/x13down_unix.html#x13past).

3. Double-click to unpack the file. You should get a directory named `x13ashtmlsrc`.

4. Go to the `x13ashtmlsrc` directory, open `makefile.g77` in the text editor and adjust the following two lines:
   ```
   FC        = /usr/local/bin/gfortran  
   LINKER    = /usr/local/bin/gfortran
   ```
   
   (you may use `which gfortran` in the terminal to make sure the path is correct)

5. Save the file under the new name: `makefile.gfortran`

6. Open the terminal, and go to the downloaded directory:

   ```
   cd ~/Downloads/x13ashtmlsrc
   ```

7. Compile the code:

   ```
   make -f makefile.gfortran
   ```

8. You may see a few warnings, but that's ok. You can test your compilation in the terminal:
   ```
   ./x13asHTML
   ```
   If everything went fine, you should get the following error that proves the working of your binary file:
   ```
   X-13ARIMA-SEATS Seasonal Adjustment Program
   Version Number 1.1 Build 9
   Execution began  Oct  4, 2014  12.46.18 

   ERROR: Must specify either an input specification file name
          (-i infile or infile) or an input metafile name (-m metafile).
   
          See Section 2 of the X-13ARIMA-SEATS Reference Manual for more
          information on how to run X-13ARIMA-SEATS.
   ```
9. You can move the newly created `x13asHTML` binary file to anywhere you want and configure it for the use in seasonal as described in the [vignette](http://cran.r-project.org/web/packages/seasonal/vignettes/seas.pdf).