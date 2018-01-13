# Creating custom plots

This tutorial discusses how to create custom plots.  Code for the existing plots are all in Graphs.py, however you can create a plot directly in your main python file.  All plots are defined as classes, where instances are sent to the GUI for display.  The file tutorial2_mbeps1.py show an example of how this is done.  The tutorial class looks like:

    class DrawWeierstrass():
        def __init__(self, numTerms, a, b):
            self.numTerms = int(numTerms)
            self.a = a
            self.b = int(b)

        def drawPlot(self, fig, axes):
            #define weierstrass function
            def fweier(x):
                return an.dot(numpy.cos(bn*numpy.pi*x))

            condition = 1.0 + 1.5*numpy.pi
            if self.numTerms < 1:
                print("Number of terms must be greater than 1 and an integer")
                return
            if numpy.abs(self.a) > 1 or self.b < 1 or self.a < 0:
                print("Not met condition 0 < a < 1")
                return
            if self.b%2 == 0:
                print("b must be odd and positive")
                return
            if self.a*self.b <= condition:            
                print("And a*b > 1 + (3/2)*pi")
                return
            n = numpy.array(range(self.numTerms)) # Generate exponents from 0 to numTerms - 1
            bn = numpy.power(self.b, n) # Raise b to powers of n
            an = numpy.power(self.a, n) # Raise a to powers of n
            xax = numpy.linspace(0,0.1,100000)
            yax = numpy.array([fweier(x) for x in xax])
            axes.plot(xax, yax)

The class DrawWeistrauss has everything need to draw a custom plot.  The constructor can take any parameters, depending on what data the plot needs.  The other method drawPlot always takes three arguments: self, fig, and axes.  Self is the reference to the instance, and is standard python.  The other two, fig and axes, are automatically passed references to the matplotlib figure and axes.  This example draw the Weirstrauss function (https://en.wikipedia.org/wiki/Weierstrass_function).  Everything in drawPlot is related to calculating the function, except the line

    axes.plot(xax, yax)

which calls matplotlib's plot function, and passes an array of xdata (xax) and y data(yax).