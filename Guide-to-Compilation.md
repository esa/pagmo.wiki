## Introduction ##

PaGMO/PyGMO 1.1.5 has been compiled and tested on 

    Windows 7 (using MinGW32 and MSVC11)
    Linux (Gentoo and Ubuntu 12.04 distribution).
    OSx (Mountain Lion with MacPort boost and python or homebrew). 

At the present time PaGMO's source code can be cloned from our git-repository 

    git clone git://git.code.sf.net/p/pagmo/code pagmo-code

For Windows systems there are also binaries available for download: [autoinstaller](https://github.com/esa/pagmo/tree/binaries)

## Compiling under Windows ##

See the following guides for compilation under Windows:

[[Guide to Compilation on Windows x86]] 

[[Guide to Compilation on Windows x86]] 

## Compiling under Unix ##

A mini-tutorial for installation from live GIT sources is also available [here](http://esa.github.com/pagmo).

If you have a unix based operating system (also mac osx), you will need to compile PaGMO from the source code. This is straight forward as far as everything works :). We will assume that you have  downloaded the git repository and that the working directory is pagmo/


1. Install the boost libraries system wide. You will need to compile boost thread and boost serialization. For PyGMO you will need a working python installation and the boost python library. For the GTOP database you will need boost date time
1. Install blas and gsl libraries (optional):
On debian based system it's possible to install blas and gsl library in this way

        sudo apt-get install libgsl0-dev libblas-dev```

1. Compile and install nlopt library (optional):. Download them from here <http://ab-initio.mit.edu/wiki/index.php/NLopt>
1. Create a directory named build within the working directory and move there:
 
        mkdir build
        cd build

1. Run ccmake to configure PaGMO (under osx this needs to be installed). Assuming a system wide installation of the application we type

        ccmake ../

1. Select the options you want. Choose to build main.cpp and/or PyGMO (the python module). Configure two times and generate. Then quit. To build the python module on debian bases system you need to install  ```python-dev``` and ```python-networkx``` packages
1. Now build the code

        make

  If you get linking errors try to run ```ldconfig```

1. Install the libraries and python module by typing

        make install

## What can go wrong? ##

Typical problems are:

1. Under windows the code has been compiled several times using minGW. Other compilers may also work, but we have not the time to check or support hem.
2. In osx, the python installation is somehow different from linux machines and the correct detection of the site-packages directory can fail and may need to be manually set through ccmake.
3. In osx, the use of homebrew is suggested. Be careful to link to the correct python binaries/headers in case you are using the homebrew python (CMake does not detect them)
