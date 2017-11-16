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

The simulation code should contain the main simulation loop.  The line `pc = PlasmaContext(in1, *args)` initializes the GUI, be creating an object that communicated with the GUI.  The first parameter of PlasmaContext is a container that stores simulation parameters.  In this case, I have created an instance of  the class Empty which has minimal variables.  In practice the container object has parameters read from a Fortran input file.  The second parameter should be left as `*args`, which are the parameters passed to main.

The last line, `PlasmaContext.runMain(main)` starts the simulation process.  runMain takes a function (in this case main) and starts it in  a background process.  This is necessary structure to keep everything cross-platform.

The next two lines after PlasmaContext (in main) are 

    pc.showGraphs(True)  # enable graphics.  Setting to false will disable graphics
    pc.clearGraphList() # remove all default graph options

The first line enables graphics.  The second line clears the default menu options from the right click menu.  

The right-click menu must be populated manually.  This is done with the initialize_menus function

    def initialize_menus(pc):
        pc.addGraph("NOPLOT", "No Plot")

Inside main(), `intialize_menus` is called after PlasmaContext using `initialize_menus(pc)`.  Currently initialize_menus is only one line, however it will become larger in most programs.  Currently, is calls one method `pc.addGraph("NOPLOT", "No Plot")`.  The method addGraph adds a new graph that can be displayed to the menu.  It takes two parameters, a name and a description:

    addGraph(name, description)

Parameter name is the name of the plot, and is used to reference the plot.  It is meant for the computer, and does not need to be human readable, but it helps for code clarity.  The description parameter should be human readable, and is what appears in the menu. 

