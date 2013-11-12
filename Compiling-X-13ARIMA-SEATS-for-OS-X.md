### Install the fortran compiler, g77

Download the free g77 packages for Intel Mac from this website: 

    http://hpc.sourceforge.net/

If your browser did not automatically unzip the file, then

    gunzip g77-bin-intel.tar.gz
     
This puts everything in `/usr/local`:

    sudo tar -xvf g77-intel-bin.tar -C /

(you need admin rights to write to the directory). 
Generate a symbolic link in `/usr/bin``:

    sudo ln -s /usr/local/bin/g77 /usr/bin/g77


### Compile X-13ARIMA-SEATS

download X-13ARIMA-SEATS sourcecode from

    http://www.census.gov/ts/x13as/unix/x13assrc.tar.gz
    
Unpack, change to the directory. Xcode (available in the Appstore) must be installed. Compile with:

    sudo make -f makefile.g77 

Inspired by: http://www.webmo.net/support/fortran_osx.html
