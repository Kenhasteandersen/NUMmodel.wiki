Requirements:
 - A new version of matlab
 - A fortran compiler
 - cmake and make

Once the library is complied, open matlab and go to the `NUMmodel/matlab` directory and test by running e.g. `baserunWatercolumn`.


## Windows

1. Download the gfortran compiler: tdm64-gcc- ... .exe from: https://jmeubank.github.io/tdm-gcc/download/. Important --> Make sure to install “all-packages” (not the default option)
2. Install Visual Studio Build Tools from: https://visualstudio.microsoft.com/downloads/ (you don't need the entire visual studio, just the build tools, which are found at the bottom of the page under "All Downloads" and "Tools for Visual Studio".
3. Open the 'Developer Command Prompt for VS ...' (You can find it by typing the name in the Start-menu) 
4. Go to the NUMmodel directory (write `cd ...`, where `...` is the path that ends with `\NUMmodel`) 
5. Write: `cmake . -G "MinGW Makefiles"`
6. Write: `nmake install`

Note: this procedure will fail if you have any special characters in the user-name (such as accents).

## Mac:

1. Install Xcode from the App Store (in principle only the command line tools are needed, but Matlab currently cannot handle that).
2. Install cmake (with homebrew this is just `brew install cmake`).
3. On *Intel Macs or Apple silicon macs with intel version of Matlab*: install gfortran (`brew install gfortran`). On *Apple silicon Macs with apple silicon version of Matlab*: download NAG fortran compiler (note: requires license)
4. Open the terminal and go to the NUMmodel directory
5. Write `cmake .` and `make install`

## Linux:
1. Install cmake.
2. Install gfortran.
3. Open the terminal and go to the NUMmodel directory
4. Write `cmake .` and `make install`


