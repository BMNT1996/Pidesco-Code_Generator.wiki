# Technichal specs of Code Generator

## Extension Point

## Services
* getOpendedFileAsCGClass - Generate a CGClass data structure of the opened file
* 
* 
* 
* 
* 
* 
* 
* 
	/**
	 * Generate a CGClass data structure of the selected file
	 * 
	 * @param file Java file to get the CGClass structure
	 * @return a CGClass of the selected file
	 */
	CGClass getFileAsCGClass(File file);

	/**
	 * Obtains the list of methods of the opened file
	 * 
	 * @return a list of CGMethods from the opened file
	 */
	CGMethod[] getCGMethods();

	/**
	 * Obtains the list of methods names of the opened file
	 * 
	 * @return a list of String with the methods names from the opened file
	 */
	String[] getMethodsNames();

	/**
	 * Obtains the list of attributes of the opened file
	 * 
	 * @return a list of CGAtributes from the opened file
	 */
	CGAttribute[] getCGAtributes();

	/**
	 * Obtains the list of attributes names of the opened file
	 * 
	 * @return a list of String with the attributes names from the opened file
	 */
	String[] getAtributesNames();

	/**
	 * Add a code to the program
	 * 
	 * @param code that should be add to the program
	 */
	void addCode(CGCode code);

	/**
	 * Generate the getter and setters of the open file
	 * 
	 * @param Getters List of attributes names that will be generated the getters
	 * @param Setters List of attributes names that will be generated the setters
	 */
	void generateGettersAndSettersFromArrayList(ArrayList<String> Getters, ArrayList<String> Setters);

	/**
	 * Generate the getter and setters of a file
	 * 
	 * @param file    Java source file where exists attributes to be generated its
	 *                getters and setters
	 * @param Getters List of attributes names that will be generated the getters
	 * @param Setters List of attributes names that will be generated the setters
	 */
	void generateGettersAndSettersFromArrayList(File file, ArrayList<String> Getters, ArrayList<String> Setters);

	/**
	 * Generate the getter and setters from a CGAtribute ArrayList
	 * 
	 * @param atributes List of attributes in CGAtributes format
	 * @param Getters   List of attributes names that will be generated the getters
	 * @param Setters   List of List of attributes names that will be generated the
	 *                  getters
	 */
	void generateGettersAndSettersFromArrayList(ArrayList<CGAttribute> atributes, ArrayList<String> Getters,
			ArrayList<String> Setters);

	/**
	 * Generate the toString for the opened file
	 * 
	 * @param Attributes List of attributes names that will be included in toString
	 * @param Methods    List of attributes names that will be included in toString
	 */
	void generateToStringFromArrayList(ArrayList<String> Attributes, ArrayList<String> Methods);

	/**
	 * Generate the toString for a file
	 * 
	 * @param file       Java source file where exists attributes to be generated
	 *                   its getters and setters
	 * @param Attributes List of attributes names that will be included in toString
	 * @param Methods    List of methods names that will be included in toString
	 */
	void generateToStringFromArrayList(File file, ArrayList<String> Attributes, ArrayList<String> Methods);

	/**
	 * Generate toString for a CGClass
	 * 
	 * @param Class      CGClass of the class that contains the information to
	 *                   generate the toString
	 * @param Attributes List of attributes names that will be included in toString
	 * @param Methods    List of methods names that will be included in toString
	 */
	void generateToStringFromArrayList(CGClass Class, ArrayList<String> Attributes, ArrayList<String> Methods);

	/**
	 * Obtains the display object used in pidesco
	 * @return the display of pidesco
	 */
	Display getDisplay();

	/**
	 * Obtains the simple codes loaded in the program
	 * @return a list of all Simple Codes
	 */
	ArrayList<SimpleCode> getSimpleCodes();
## UML

**NOTE: Open the image in a new tab to see it better**

![](https://user-images.githubusercontent.com/44981097/50060454-1a4fd700-018c-11e9-8e54-831ff3fd3efe.png)

## Knows Issues

* The CGCode path is incorrect, at the moment the file is created in the eclipse folder.
* Getters and Setters don't print primitives. Problem in CG_AST_Processing class.
* All window generated don't implements scroller. This is a problem when the list of attributes or methods is too big.