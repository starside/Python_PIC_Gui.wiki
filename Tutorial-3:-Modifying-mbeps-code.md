# Modifying the electrostatic code

This tutorial shows how to modify the electrostatic code, by creating a new graph.  The goal is to plot a history of the electric potential on the y axis, and time on the x axis.  If there are 512 positions for which the potential is defined, and 5000 time steps, then the plot would be 512 x 5000.  

Right before the main simulation loop we create an array to store the history of potential data:

    227> potentialimage = numpy.array([])

Above 227> refers to the line number in tutorial3_mbeps1.py.  Inside the main loop, in the ntp diagnostic code, there are 4 new line:

    354>potentialimage = numpy.append(potentialimage, s1.sfield[0:nx])
    355>randim = scaleByColumn(numpy.reshape(potentialimage, (len(potentialimage)/nx, nx) ))
    356>pc.showSimpleImage('POTENTIALvTIME', numpy.transpose(randim), "Time=" + str(ntime * in1.dt), \
    357>    extent=(0, ntime*in1.dt, 0, nx), title="Potential vs Time", early=in1.ntp, norm=None)

Line 354 appends the current timesteps potential data to the 1D array potentialimage.  Line 355 calls numpy.reshape, to reshape the array to a 2D image, and scaleByColumn rescales the potential between 0 and 1.  The real magic is line 356, showSimpleImage is defined in Graphs.py, and is used to plot arbitrary image data.  The first field 'POTENTIALvTIME' is the computer's ID for the plot.  The second field is the image data, which needs to be transposed.  The third parameter is a plot label, which displays the simulation time.  The optional parameter extent is the horizontal and vertical plot labels. Title is obviously the plot title, early tells the plotting engine how often the plot is displayed, and norm=None controls color normalization.  In this case, None specifies matplotlib's default.