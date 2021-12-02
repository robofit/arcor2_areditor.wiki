The **Editor** is a AR-related part of the application, which is responsible for any 3D visualisation and interaction. There is **Scene Editor** for creating and editing of scenes and **Project Editor** for creating and editing of projects. Detailed information of these two editors are to be found in respective pages. Here you can find common information, shared between both editors. 

## Hamburger menu

In the **Editor** hamburger menu can be seen hostname or IP address of the **ARServer** in the top line, followed by several buttons:

* Save logs
    * Saves all notifications, errors and communication with the server into local file and uploaded to the **ARSever** as well
* Show notifications
    * Shows all notifications since the app started
* Disconnect
    * Disconnects from the server
* Exit
    * Turns off the application

[[/images/editorHamburgerMenu.png]]

## Main editor settings

Main editor settings contains useful settings related to augmented reality and AREditor itself. It could be found under the gear wheel icon in Home category. 

[[/images/leftMenuMainSettings.png]]

### AR-related settings
The first tab (with AR icon) contains AR-related settings:

* VR Mode
    * Turns on and off the [VR mode](https://github.com/robofit/arcor2_areditor/wiki/VR-Mode)
* Show calibration elements
    * Shows / hides calibration elements, i.e. box above detected markers and on the position of the main anchor
* Show trackables
    * Shows / hides planes detected by ARCore framework
* Automatic re-calibration
    * Turns on and off automatic recalibration, i.e. decides if the application should try to recalibrate its position in regular intervals, or if it should recalibrate only on demand
* Automatic recalibration time
    * The interval (in seconds) for automatic recalibration


[[/images/mainSettingsMenuAR.png]]

### Project parameters
The second tab is available only for project editor and contains a list of all project parameters in the current project with their value. In the lower part of the menu, a Add project parameter button is presented, which could be used to create a new project parameter. 

[[/images/mainSettingsMenuEditorProjectParameters.png]]

By clicking on any of the listed paramters, a parameter detail dialog is shown to the user. In this dialog, the name and value of the parameter could be altered. Using the trash can in the top right corner the parameter could be removed. When new parameter is beeing created, the type of the parameter could be set as well. At the moment, the _string_, _integer_, _boolean_ and _double_ parameters are supported.

[[/images/projectParameterDetail.png]]

### Editor settings

The third tab with the icon of gear wheel contains following settings of the AREditor:

* Connections visible (only available in project editor)
    * Decides, whether or not the connections between actions should be visible
* Orientations visible (only available in project editor)
    * Decides, whether or not the arrows, representing AP orientation, should be visible
* Interactable
    * Decides, whether or not the action objects could be interacted with (could be used to temporarily disable any interaction with action objects, e.g. in cases when editing program and only interaction with AP or actions is desirable)
* Show robots EE
    * Decides, whether or not the arrows, representing robots end effectors, should be visible
* Visibility
    * Global settings of action objects visibility
* AP size (only available in project editor)
    * Global settings of action points dimensions
* Project service URI
    * Settings of location, where models of action objects and robots are available

[[/images/mainSettingsMenuEditorProject.png]]

## Selector menu

Selector menu, combined with _Crosshair_ in the center of the screen, servers as the main interaction widget for object selection. It has four tabs on the lower side of the menu: _Aim_, _Alphabet_, _NoPose_ and _BlockList_. A four filter buttons are presented on the top edge, which allows users to disable _robots_, _action objects_, _action points_ and _actions_ from interaction. In the middle of the menu a list of objects is located. Each item of the list consists of a icon of the object, followed by its name. 

[[/images/selectorMenuAim.png]]

The list of the items is hierarchical, meaning i.e. _actions_ or _orientations_ are subitems of action points, _end effectors_ are subitems of robots etc.

### Pre-selected and lock-selected objects ###

Using the raytracing, the selector menu constantly looking for _nearest_ object, based on custom metric. The _nearest_ object gains yellow overlay around its item in the list and also around the 3D object itself. When the user _clicks_ on the objects item in the selector menu, the selection becomes _locked_, the item gets red background and the objects will remain selected regardless of tablet motion. By _clinking_ on the selected item the objects will be _unlocked_ and the application will start to looking for _nearest_ object again. By _clicking_ on another object while some is already _locked_, the original will gets _unlocked_ and the new one will gets _locked_.

[[/images/preSelected.png]]
[[/images/lockSelected.png]]

### Aim selector menu ###

This is the default variant of selector menu, which shows a subset of objects, based on the position of the tablet and the _Crosshair_ in the middle of the screen.

[[/images/selectorMenuAim.png]]

### Alphabet selector menu ###

In this tab, all objects in the scene (except for those on blocklist) are presented in the list. All of them are collapsed by default, meaning that to find any action, the user needs to expand related _action point_.

[[/images/selectorMenuAlphabet.png]]

### NoPose selector menu ###

All objects which has not defined pose (i.e. any services) are located in this tab. These objects could not be selected using the _Aim selector menu_ as they are not visualised in the scene.

[[/images/selectorMenuNoPose.png]]

### Blocklist selector menu ###

This tab contains all action objects which had been put on the blocklist. 

[[/images/selectorMenuBlocklist.png]]

## Object manipulation menu

## Objects management

### Names

> něco o tom jak se automaticky pojmenují objekty, jak je přejmenovat apod

### Removal

### Duplication