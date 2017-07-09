# Installation of GUI

## Build Environment
Building the Python Gui and underlying Fortran requires Python 2.7, as well as a working Fortran compiler (such as gfortran) and gcc.

## Building from source
For Linux and OS X, open a terminal and cd to the project directory, Python_PIC_Gui.  Then type 
     make python
This should build the Fortran and C source files.  This requires a supported fortran compiler, such as gfortan, gcc for C files and Numpy (which provides f2py).  Numpy is a python package, so you must also have a working version of python 2.7, with the development header files.  

## Required Packages
The GUI requires several packages: wxPython, matplotlib, numpy, ffmeg, and python 2.7.  These are all standard packages, and can be installed using common build tools. Check the install instructions for your platform.  There are some special considerations for OS X.

On Ubuntu and Debian based distributions, apt-get should be able to install ffmpeg and python.  Use pythons package manager pip to install matplotlib and numpy.  ffmpeg is on apt-get.

To install wxPython on OS X and Linux type:

    pip install wxpython

For more instructions see https://wiki.wxpython.org/How%20to%20install%20wxPython

# OS X
OS X comes with an Apple version of Python.  Any OS X release with Python 2.7 should work with Python PIC GUI.  In principle, any Framework build of Python should work (but has not been tested, for example, with Homebrew).

## Developer Tools
The Apple developer tools are required to compile the Python module.  The Xcode Command Line Tools are sufficient, and are a much smaller install than the full Xcode package. These are free from https://developer.apple.com/ however you will need to register a free appleID .If you already have Xcode, you can skip this.

## Fortran
If gfortran is not present on your system, download and install the free package from http://hpc.sourceforge.net/

## Installing requirements
On OS X some packages are easiest to install with easy_install.  Check if the commands are installed on your system: f2py, virtualenv, pip.  Also, ensure f2py is for numpy version >= 1.7.1.  If any of these conditions are not met on your system, use the commands:

    sudo easy_install numpy>=1.7.1
    sudo easy_install pip
    sudo easy_install virtualenv

ffmpeg is required if you want to save movies, but is not required for basic functionality.  To install, download and follow their instructions

    https://ffmpeg.org/download.html

## Installing the PIC GUI (What you came here to do!)
In an appropriate location (such as your home folder) download the code:

    git clone https://github.com/starside/Python_PIC_Gui.git
    cd Python_PIC_Gui

Now we have to install some packages.  This was not in the previous section because the downloaded folder has an automated script to make this part easy.

    pip install -r requirements.txt

The last step before the program runs, you need to compile the Fortran to a python library:

    make python

Now everything should be good to go!  To run a simple electrostatic example, type:

    cp Examples/input.plasma input1
    python gui_mbeps1.py

# Stand-Alone Packages

For OS X, and certain versions of Linux we provide stand-alone packages that require no installation.  Currently we provide one for OS X El Capitan.



