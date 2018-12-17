# Technical specs of Code Generator

## Extension Point

The Code Generator have one extension point. This extension point is done through the CGCode interface. This interface presents the following methods:

* `getCodeType` - Obtain the type of the code (by default is considered as PLUGIN for a easier extensibility)
* `getCodeName` - The name of the code used to be showed in the list of the graphic interface
* `resultCodeToWrite` - Returns the code that should be write at the cursor

In order to develop plugins for Code Generator, the only requirement is a class that implements this interface.

## Services

This is the list of services provide by Code Generator.

* `getOpendedFileAsCGClass` - Generate a CGClass data structure of the opened file
* `getFileAsCGClass` - Generate a CGClass data structure of the selected file
* `getCGMethods` - Obtains the list of methods of the opened file
* `getMethodsNames` - Obtains the list of methods names of the opened file
* `getCGAtributes` - Obtains the list of attributes of the opened file
* `getAtributesNames` - Obtains the list of attributes names of the opened file
* `addCode` - Add a code to the program
* `generateGettersAndSettersFromArrayList` - Generate the getter and setters to the file
* `generateToStringFromArrayList` - Generate the toString to the file
* `getDisplay` - Obtains the display object used in pidesco
* `getSimpleCodes` - Obtains the simple codes loaded in the program

To use a service from Code Generator you only have to access the service interface using service reference, then you call the service, like this:

`BundleContext context = GraphicalSimpleCodeActivator.getContext();`

`ServiceReference<CodeGeneratorServices> serviceReference = context.getServiceReference(CodeGeneratorServices.class);`

`CodeGeneratorServices codeGeneratorServ = context.getService(serviceReference); `

`Display display = codeGeneratorServ.getDisplay()`

## UML

**NOTE: Open the image in a new tab to see it better**

![](https://user-images.githubusercontent.com/44981097/50060454-1a4fd700-018c-11e9-8e54-831ff3fd3efe.png)

## Knows Issues

* The CGCode path is incorrect, at the moment the file is created in the eclipse folder.
* Getters and Setters don't print primitives. Problem in CG_AST_Processing class.
* All window generated don't implements scroller. This is a problem when the list of attributes or methods is too big.