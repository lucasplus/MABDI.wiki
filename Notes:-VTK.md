## TODO

* [Close vtk window](http://stackoverflow.com/questions/15639762/close-vtk-window-python)

* [vtkDistancePolyDataFilter example](http://www.vtk.org/Wiki/VTK/Examples/Cxx/PolyData/DistancePolyDataFilter)

## Resources 

* [Introduction to Python and VTK](http://www.cb.uu.se/~aht/Vis2014/lecture2.pdf) - presentation made for a class with a good summerization of main concepts. 

* [Surface Extraction with VTK and Python](https://pyscience.wordpress.com/2014/09/11/surface-extraction-creating-a-mesh-from-pixel-data-using-python-and-vtk/) - Very important step of MABDI worked out.

* [iPython Notebook and VTK](https://pyscience.wordpress.com/2014/09/03/ipython-notebook-vtk/) - how to show vtk renderings in an iPython Notebook

* [vtk's wiki](http://www.vtk.org/Wiki/VTK/Tutorials)

* [Pdf with pictures of different vtk type (unstructured grid, polydata, and more)](http://vis.computer.org/vis2004/DVD/tutorial/tut_5/notes_3.pdf)

* [Camera moving](https://semisortedblog.wordpress.com/2014/09/04/building-vtk-user-interfaces-part-3c-vtk-interaction/) Has lots of code

## Version 6.3 vs 7.0

Latest vtk build from from anaconda is 6.3. It doesn't include a [large commit](https://github.com/Kitware/VTK/commit/f020ebb6a32d1e24233ba520a118bc8a7dbc4db0)  on Jan  4, 2016 done to the python algorithm pipeline. From the commit message:
> The way algorithms were updated (made to execute) with request meta-data (such as update extent) was very error prone and counter-intuitive. Added new methods to make updating with meta-data easier. I also deprecated a number of methods to set request meta-data. This will encourage developers to migrate to the new API which is less error-prone.

## Concepts

* Pixel coordinate system
  * (column, row)
  * 0 based index
  * origin starting at bottom left

* Coordinate systems
  * [Description from vtkCoordinate.h](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkCoordinate.h#L26)
    * DISPLAY -             x-y pixel values in window
    * NORMALIZED DISPLAY -  x-y (0,1) normalized values
    * VIEWPORT -            x-y pixel values in viewport
    * NORMALIZED VIEWPORT - x-y (0,1) normalized value in viewport
    * VIEW -                x-y-z (-1,1) values in camera coordinates. (z is depth)
    * WORLD -               x-y-z global coordinate values
    * USERDEFINED -         x-y-z in User defined space

* Pixel point to 3d point (project the depth image)
  * For a single point  
    * vtkWorldPoint [example](http://www.vtk.org/Wiki/VTK/Examples/Cxx/Interaction/WorldPointPicker)
    * [Where the magic happens in the source code](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkWorldPointPicker.cxx#L30)
  * Doing it the hard way. Better for multiple points.
    * [vtkRenderer's ViewToWorld()](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkRenderer.cxx)
    * [vtkViewport's DisplayToView()](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkViewport.cxx)
    * [vtkCamera's GetCompositeProjectionTransformMatrix()](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkCamera.cxx)
    * [vtkWorldPointPicker's Pick()](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkWorldPointPicker.cxx)

## VTK design

* Pipeline
  * [Wiki write-up of vtk pipeline design](http://www.vtk.org/Wiki/VTK/Tutorials/New_Pipeline) - for filters and algorithms.
  * [Blog post (part 1 of 2)](https://blog.kitware.com/a-vtk-pipeline-primer-part-1/)

## Code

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

* numpy_interface (module provided from vtk) [5 part blog post from kitware](https://blog.kitware.com/improved-vtk-numpy-integration-part-2/)
  * dataset_adapter module which is part of numpy_interface - This module was designed to simplify accessing VTK datasets and arrays from Python and to provide a numpy-style interface.

* Surface reconstruction
  * [Algorithms review and comparison](https://www.academia.edu/3150371/Surface_Reconstruction_Algorithms_Review_and_Comparison?auto=download)
  * [3d data types](http://www.vtk.org/Wiki/VTK/Tutorials/3DDataTypes) (structured and unstructured)
  * Structured data 
    * [Triangulate terrian map example](http://www.vtk.org/Wiki/VTK/Examples/Cxx/Filters/TriangulateTerrainMap)
    * [Image to polydata filter](http://www.vtk.org/Wiki/VTK/Examples/Cxx/Images/ImageToPolyDataFilter)

## Berk Geveci Blog Posts [link](http://berkgeveci.github.io/)

* vtkPythonAlgorithm is great [link](http://berkgeveci.github.io/2014/09/05/vtk-python-algorithm/)
* A VTK pipeline primer [1](http://berkgeveci.github.io/2014/09/18/pipeline/),[2](http://berkgeveci.github.io/2014/10/05/pipeline-2/),[3](http://berkgeveci.github.io/2014/10/26/pipeline-3/). Source code for examples [here](https://github.com/berkgeveci/berkgeveci.github.io/blob/jekyll/code/2014-09-16-pipeline/pipeline.py)
  * Methods representing pipeline passes
    * RequestInformation
      * The pass where the sources (usually readers) tell downstream algorithms about what is available for them to request. One example is timesteps available. 
    * RequestUpdateExtent - Starts downstream and continues upstream. Unlike the other two.
    * RequestData 
* Developing HDF5 readers using vtkPythonAlgorithm [link](http://berkgeveci.github.io/2014/09/13/h5py-reader/)
  * Concrete example of reader (source) implemented with vtkPythonAlgorithm
* Streaming in VTK : Time [link](http://berkgeveci.github.io/2014/11/09/streaming-time/)

## Ideas for contributing
* vtkCoordinate would be the most ideal way to project the depth image. Right now I have to use vtkWorldPoint. It would be nice if it automatically got the z value from the renderer. 
* vtk colors support for python needs help. [Here](https://github.com/Kitware/VTK/blob/f227ff07411d707a9cca716cc3c20732283abc40/Interaction/Style/Testing/Python/TestStyleBaseSpike.py#L26) is a class that actually makes it better 