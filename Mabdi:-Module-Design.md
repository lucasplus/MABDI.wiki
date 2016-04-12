## Rough outline

For user:
* SimulateScenario.py
* MabdiEngine.py

Internal:
* _SimulateSensor.py
  * Caller is responsible for updating the actors being used by an instance vtkRenderer
  * Options for offscreen rendering
  * Should check for changes of camera parameters during render for peace of mind
  * Should have ability to add noise to measurements 

Custom filters:
  * DepthImageFilter - Generate depth image from vtkRenderWindow. (could also be vtkPolyData if I wanted to take care of the rendering internally)
  * PointCloudFilter - Generate point cloud from depth image. Meaning project from pixel coordinates to world coordinates.
  * ClassifierFilter - Classify the depth points based on image differencing between the expected and actual. 