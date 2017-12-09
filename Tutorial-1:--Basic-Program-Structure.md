# Introduction

CURRENTLY ROUGH DRAFT

This tutorial will cover the basic structure of a program that utilizes the python GUI.  The sub-directory Python_PIC_GUI/Tutorials contains all the complete example tutorials.  This document will cover tutorial1_mbeps.py which is a version of gui_mbeps1.py that has had most of the functionality stripped out.

# Basic Code Structure

The GUI code runs in two processes, the simulation process and the GUI process, which communicate via a pipe.  If that makes no sense to you, it is not essential to understand.  However it does impose a certain minimal structure on the programs that use the python GUI.

the interface to the GUI is in a file called ProceduralInterface.py, which is included using:

    sys.path.append('./gui')
    from ProceduralInterface import *

The structure for any program should follow the following pattern:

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

At this stage, the code will not do anything, so lets display a frame.  A frame is a window that contains one or more plots (currently 4 plots is the maximum).  The user can create a new frame by clicking the "New Frame" button, or you can open one in code with the command:

    pc.newFrame("Layout1", ["NOPLOT"])

The first parameter is a string that describes the layout.  The options are "Layout1", "Layout2v", "Layout2h", "Layout3", and "Layout4".  The "h" and "v" denote a horizontal or vertical layout.  The second parameter is a list of plots to display in the frame.  It should correspond to the name of a graph specified in the menu.

The gui does not automatically know how long a simulation it, it must be specified with:

    pc.updateSimInfo({"tend": in1.tend}) #End time of the simulation

Note that it takes a dictionary as a parameter, where the keys will correspond to variable names in the container object.  Since python is dynamically typed, these variables can be specified with a string.

The tutorial simulation loop is extremely minimal:

    nstart = 0
    nloop = 100
    for ntime in xrange(nstart, nloop):
        print "ntime = ", ntime
        curtime = ntime * in1.dt
        if ntime == nstart:
            pc.runOnce()
        pc.setTime(curtime, in1.dt)
        pc.getEvents()  #Waits here for GUI
        pc.fastForward()

Most of this code is generic and can be copy-pasted into an arbitrary simulation.  The method `runOnce()` runs one timestep.  `setTime` sets the simulation time as displayed by the GUI.  `fastForward()` allows fast-forwarding.  The most important line is `getEvents()`.  Get events waits for commands from the GUI.  It will pause the for loop until commanded to proceed by the user doing something like clicking "Run Continuously", "Step" or "Run Chunk".  This is what allows the simulation to take interactive control.

The full program looks like:
```python
    # -----------------------------------------------------------------------
    # 1D Electrostatic OpenMP PIC code
    # written by Viktor K. Decyk and Joshua Kelly, UCLA
    # copyright 2016, regents of the university of california
    import sys
    import math
    import numpy
    from types import *  # This is required for the rightType function

    """
    This imports the gui code
    """
    sys.path.append('./gui')
    from ProceduralInterface import *

    class Empty:
        def __init__(self):
            self.dt = 0.1
            self.tend = 100

    """
    Define function that initializes menus
    """
    def initialize_menus(pc):
        pc.addGraph("NOPLOT", "No Plot")


    def main(*args):
        # Create simulation container
        in1 = Empty()
        # init GUI
        pc = PlasmaContext(in1, *args)  # Create GUI
        pc.showGraphs(True)  # enable graphics.  Setting to false will disable graphics
        pc.clearGraphList()  # remove all default graph options
        """
        Initialize default windows
        """
        initialize_menus(pc)
        pc.newFrame("Layout1", ["NOPLOT"])
        # sends data the GUI may want to know about the simulation
        pc.updateSimInfo({"tend": in1.tend})    #End time of the simulation
        #
        # * * * start main iteration loop * * *
        nstart = 0
        nloop = 100
        for ntime in xrange(nstart, nloop):
            print "ntime = ", ntime
            curtime = ntime * in1.dt
            if ntime == nstart:
                pc.runOnce()
            pc.setTime(curtime, in1.dt)
            pc.getEvents()  #Waits here for GUI
            pc.fastForward()

        #Keep GUI responsive
        pc.wait(in1)

    if __name__ == "__main__":
    PlasmaContext.runMain(main)
```