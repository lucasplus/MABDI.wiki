## Maybe

* Animate in an iPython notebook. One way to show movement through time in the scenario. I don't like that it uses a not well known package. [link](https://jakevdp.github.io/blog/2013/05/28/a-simple-animation-the-magic-triangle/)

## Anaconda, Conda, pip, and virtualenv

While these things are not actually packages, they manage packages so I am putting notes about them here. For my development I am using anaconda. 

* [conda and pip translator](http://conda.pydata.org/docs/_downloads/conda-pip-virtualenv-translator.html)

## VTK

* [(Github) VTK/Wrapping/Python](https://github.com/Kitware/VTK/tree/master/Wrapping/Python) 
  * [numpy_support](https://github.com/Kitware/VTK/blob/master/Wrapping/Python/vtk/util/numpy_support.py) in [VTK/Wrapping/Python/util](https://github.com/Kitware/VTK/tree/master/Wrapping/Python/vtk/util) also [unit tests](https://github.com/Kitware/VTK/blob/master/Common/Core/Testing/Python/TestNumpySupport.py)
* Classes
  * [vtkRenderer](http://www.vtk.org/doc/nightly/html/classvtkRenderer.html)
  * [vtkRenderWindow](http://www.vtk.org/doc/nightly/html/classvtkRenderWindow.html)
  * [vtkCamera](http://www.vtk.org/doc/nightly/html/classvtkCamera.html)

* Python example of reconstructing a surface. [link](https://github.com/Kitware/VTK/blob/master/Examples/Modelling/Python/reconstructSurface.py)
* Python example of ICP. [link](http://www.vtk.org/Wiki/VTK/Examples/Python/IterativeClosestPoints)
* [vtkImageData to Numpy](http://stackoverflow.com/questions/12754971/how-to-convert-a-3d-vtkdataset-into-a-numpy-array)

* Point cloud data and plotting
  * [Example plotting a point](http://www.vtk.org/Wiki/VTK/Examples/Python/GeometricObjects/Display/Point)
  * [Create random point cloud](http://www.vtk.org/Wiki/VTK/Examples/Cxx/PolyData/PointSource)
  * [vtkPolyData doc](http://www.vtk.org/doc/nightly/html/classvtkPolyData.html#details) - object used to store vetice data amongst others.

## iPython / Jupyter

* Way to embed video into notebook. [link](http://stackoverflow.com/questions/18019477/how-can-i-play-a-local-video-in-my-ipython-notebook)
* Use html magic keyword [link](http://ipython.readthedocs.org/en/stable/interactive/magics.html?highlight=magics) ; [more conscise list](http://jupyter.cs.brynmawr.edu/hub/dblank/public/Jupyter%20Magics.ipynb)

## OpenCV 

* Create a video from images [link](http://stackoverflow.com/questions/14440400/creating-a-video-using-opencv-2-4-0-in-python)

## Numpy

* [routines](https://docs.scipy.org/doc/numpy/reference/routines.html)
* [quick start tutorial](https://docs.scipy.org/doc/numpy-dev/user/quickstart.html)
* [numpy for matlab users](http://mathesaurus.sourceforge.net/matlab-numpy.html)

## Matplotlib

* [3d surface example](http://matplotlib.org/1.4.1/examples/mplot3d/trisurf3d_demo.html)

## Code is beautiful

* [Visualize the complexity of my code](http://quantifiedcode.github.io/code-is-beautiful/) - this would be really neat to do for mabdi at the end.