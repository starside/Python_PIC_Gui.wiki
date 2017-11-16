# Introduction

This tutorial will cover the basic structure of a program that utilizes the python GUI.  The sub-directory Tutorials contains the complete example tutorials.  This document will cover tutorial1_mbeps.py which is a version of gui_mbeps1.py that has had most of the functionality stripped out.

# Basic Code Structure

The GUI code runs in two processes, the simulation process and the GUI process, which communicate via a pipe.  If that makes no sense to you, it is not essential to understand.  However it does impose a certain minimal structure on the programs that use the python GUI.

the interface to the GUI is in a file called ProceduralInterface.py, which is included using:

    sys.path.append('./gui')
    from ProceduralInterface import *

The structure for any program should follow the following patter:

    class Empty:
        def __init__(self):
            self.dt = 0.1
            self.tend = 100

    def main(*args):
        in1 = Empty()
        pc = PlasmaContext(in1, *args) # Create GUI
        ...Do Stuff...

    if __name__ == "__main__":
        PlasmaContext.runMain(main)

The simulation code should contain the main simulation loop.  The line `pc = PlasmaContext(in1, *args)` initializes the GUI.  The first parameter of PlasmaContext is a container that stores simulation parameters.  In this case, I have created an instance of  the class Empty which has minimal variables.  In practice the container object has parameters read from a Fortran input file.  The second parameter should be left as `*args`, which are the parameters passed to main.

The last line, `PlasmaContext.runMain(main)` starts the simulation process.  runMain takes a function (in this case main) and starts it in  a background process.  This is necessary structure to keep everything cross-platform.

