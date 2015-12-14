## Installing Python and packages

I installed Python 2.7 using [Anaconda.](https://www.continuum.io/downloads) This is by far the easiest way to get up and running with Python and multiple packages. It is a distribution of Python that uses the Conda package manager to manage the packages of Python that you have installed. Much in the same way `apt-get` works on Linux. 
 
I am using Python 2.7 because VTK [is regularly tested](http://www.vtk.org/Wiki/VTK/Python_Wrapping_FAQ#Python_Versions) with 2.7. 

Packages
* `conda install vtk` (this was the primary reason to use Anaconda. Installing vtk was a breeze.)

## IDE

Going with Visual Studio because it is free, works with Github, and has a very mature looking set of [Python Tools.](https://www.visualstudio.com/en-us/features/python-vs.aspx)

## Plotting

I plan to use the [plotly](plot.ly) library to generate graphics.