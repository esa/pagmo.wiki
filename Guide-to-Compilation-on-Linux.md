## Compiling under Unix ##

If you have a unix based operating system (also mac osx), you will need to compile PaGMO from the source code. This is straight forward as far as everything works :). We will assume that you have downloaded the git repository and that the working directory is pagmo/


1. Install the boost libraries system wide. You will need boost thread and boost serialization. For PyGMO you will need boost python. For the GTOP database you will need boost date-time.

1. Install blas and gsl libraries (optional):
On debian based system it's possible to install blas and gsl library in this way

        sudo apt-get install libgsl0-dev libblas-dev

1. Compile and install nlopt library (optional):. Download them from here <http://ab-initio.mit.edu/wiki/index.php/NLopt>
1. Create a directory named build within the working directory and move there:
 
        mkdir build
        cd build

1. Run ccmake to configure PaGMO (under osx this needs to be installed). Assuming a system wide installation of the application we type

        ccmake ../

1. Select the options you want. Choose to build main.cpp and/or PyGMO (the python module). Configure two times and generate. Then quit. To build the python module on debian based system you need to install  ```python-dev``` and ```python-networkx``` packages

1. Now build the code

        make

1. Install the libraries and python module by typing

        make install

1. Update the libraries database so that the newly installed pagmo libraries (static and dynamic) are found
        
        sudo ldconfig
