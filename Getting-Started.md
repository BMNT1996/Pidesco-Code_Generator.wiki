# Getting Started -- Develop a plugin for code generator
This will be a tutorial/example of the development of a plugin for the Code Generator plugin of Pidesco.
## Fetch Code Generator component and Pidesco components
Before you can start developing plugins for this component, you need to fetch the Code Generator component and the Pidesco components.

Core Components ([Pidesco](https://github.com/andre-santos-pt/pidesco))
* `pt.iscte.pidesco` (main component)
* `pt.iscte.pidesco.projectbrowser` (project browser view)
* `pt.iscte.pidesco.javaeditor` (Java editor)

Code Generator Component ([Code Generator](https://github.com/BMNT1996/Pidesco-Code_Generator))
* `pt.iscte.pidesco.codegenerator` (Code Generator)

## Write the plugin
These steps will be very similar to the steps needed to develop a plugin for the Pidesco core. You can find these steps [here](https://github.com/andre-santos-pt/pidesco/wiki/Getting-Started).

### Create a plugin project
You need to go in your eclipse and create a new plugin project.
Make sure that you are using as "execution enviroment" JavaSE-1.8 to avoid bugs for incompatibility
### Add dependences
You can add dependences in the dependencies tab that you can find in MANIFEST.MF view.
Make sure that you add all the foloowing dependences 
* `pt.iscte.pidesco` (main component)
* `pt.iscte.pidesco.codegenerator` (code generator component)
* `org.eclipse.swt` (for graphical interface widgets)

### Create extensions
You can create extensions in the extention tab that you can find in MANIFEST.MF/plugin.xml view.
The first step is to select the extention point pt.iscte.pidesco.codegenerator.code
The optional second step is to set the Id and the Name of the extention

### Develop a class to the interface
In order to create a plugin for the code generator, you should create a class that implements the interface pt.iscte.pidesco.codegenerator.extensibility.CGCode and indicates it in the respective box, as showned in the image below.

# Test the plugin
To test your plugin, you need to create a run configuration for Pidesco and make sure that your plugin is enabled.
![](https://ibb.co/dfwN23C)
![](https://ibb.co/zxgcD7b)