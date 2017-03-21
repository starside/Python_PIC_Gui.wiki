# Installation of GUI

## Building from source
For Linux and OS X, open a terminal and cd to the project directory, Python_PIC_Gui.  Then type 
     make python
This should build the Fortran and C source files.  This requires a supported fortran compiler, such as gfortan, gcc for C files and Numpy (which provides f2py).  Numpy is a python package, so you must also have a working version of python 2.7, with the development header files.  

## Required Packages
The GUI requires several packages: wxPython, matplotlib, numpy, ffmeg, and python 2.7.  These are all standard packages, and can be installed using common build tools. Check the install instructions for your platform.  There are some special considerations for OS X.

On Ubuntu and Debian based distributions, apt-get should be able to install ffmpeg and python.  Use pythons package manager pip to install matplotlib and numpy.  ffmpeg is on apt-get.

To install wxPython, see https://wiki.wxpython.org/How%20to%20install%20wxPython

On OS X, use our installer: https://github.com/starside/wxPythonMac

# OS X
Newer version of OS X require a special version of wxPython.  We provide a binary installer (On OS X, use our installer: https://github.com/starside/wxPythonMac).  However, if you already have a working version of wxPython, you do not need our special version.

On OS X, you need to use the python version that comes with the system, or a properly compiled Framework Python.  If you do not know what this is, just use python that came with your mac.  To install the required packages, easy install is the simplest way.  Type:

    sudo easy_install numpy
    sudo easy_install matplotlib

ffmpeg is required if you want to save movies, but is not required for basic functionality.  To install, download and follow their instructions

    https://ffmpeg.org/download.html




# Stand-Alone Packages

For OS X, and certain versions of Linux we provide stand-alone packages that require no installation.  Currently we provide one for OS X El Capitan.



