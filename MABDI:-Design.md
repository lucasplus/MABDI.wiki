## Rough outline

MabdiEngine.py
  * Joins all my custom filters 
  * Animate with vtkAnimate?

Custom filters:
  * FilterDepthImage - Generate depth image from vtkRenderWindow. (could also be vtkPolyData if I wanted to take care of the rendering internally)
  * FilterClassifier - Classify the depth points based on image differencing between the expected and actual. 
  * FilterDepthImageToSurface - Generate point cloud from depth image. Meaning project from pixel coordinates to world coordinates.
  * FilterWorldMesh - Append polydata from each iteration to a global mesh.