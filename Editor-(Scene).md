## Action objects

An action object is describing some real part, device, or robot of the workspace. It can have methods (so-called Actions). It may or may not have a pose, collision model, URDF model (robots only), etc. They can represent physical objects (box, tester, robot, etc.) or they can represent virtual objects, such as collisions (safety walls, collision bounding boxes).

### Visualization in the scene

Action objects are visualized as 3D models (they can have mesh, or can be visualized as a simple object - cube, sphere, or cylinder). The types of action objects need to be defined on the ARServer, along with their model and/or available actions.

### Adding to the scene

If a type of action object is defined on the ARServer, its instance can be added to the scene. 

[[/images/addAO.png]] [[/images/addAOlist.png]]

After clicking on the wanted object type, a dialog with parameters adjustment pops up, where a name can be defined. In the case of robots, there are also parameters such as URL and port on which the robot is connected to the ARServer. After filling the parameters and clicking the Create button, an action object is created and added to the scene. It is added 0.6 m in front of the camera.

[[/images/addAOdialog.png]]

### Parameters settings

Parameters of action object that is already added to the scene can be changed by hitting the _Utility_ and _Open menu_ button in the left menu. 

[[/images/AOparametersettings.png]]

### Positioning of action object

#### Manual positioning

See [Editor | Object manipulation](https://github.com/robofit/arcor2_areditor/wiki/Editor-%7C-Common#object-manipulation-menu)

#### Action object aiming

## Virtual collision objects

### Visualisation in the scene

### Adding to the scene

### Positioning 

#### Manual positioning

#### Scaling
