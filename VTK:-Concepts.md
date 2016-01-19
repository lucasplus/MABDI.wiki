
## Resources

* [vtk's wiki](http://www.vtk.org/Wiki/VTK/Tutorials)

## Coordinate systems

* [Description from vtkCoordinate.h](https://github.com/Kitware/VTK/blob/master/Rendering/Core/vtkCoordinate.h#L26)
  * DISPLAY -             x-y pixel values in window
  * NORMALIZED DISPLAY -  x-y (0,1) normalized values
  * VIEWPORT -            x-y pixel values in viewport
  * NORMALIZED VIEWPORT - x-y (0,1) normalized value in viewport
  * VIEW -                x-y-z (-1,1) values in camera coordinates. (z is depth)
  * WORLD -               x-y-z global coordinate values
  * USERDEFINED -         x-y-z in User defined space

## VTK design

* [Wiki write-up of vtk pipeline design](http://www.vtk.org/Wiki/VTK/Tutorials/New_Pipeline) - for filters and algorithms.