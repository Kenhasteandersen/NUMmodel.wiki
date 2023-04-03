Requirements:
 - A new version of matlab
 - A fortran compiler
 - make

## Windows

1. Download tdm64-gcc- ... .exe from: https://jmeubank.github.io/tdm-gcc/download/ 

    Important --> Make sure to install “all-packages” (not the default option)

2. Install Visual Studio Code from: https://code.visualstudio.com/

3. Install Visual Studio Build Tools from: https://visualstudio.microsoft.com/downloads/

4. In the Visual Studio Code install the following extensions: C/C++, Modern Fortran, Code Runner

5. Open the 'Developer Command Prompt for VS ...' (You can find it by typing the name in the Start-menu) 

6. Go to the NUMmodel directory (cd ...) 

7. Write: cmake . -G “MinGW Makefiles”

8. Write: nmake install

## Mac

