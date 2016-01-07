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