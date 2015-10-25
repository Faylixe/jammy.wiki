# Addon API

Jammy provides an API for extending supported language. Such extension should be implemented in a dedicated Eclipse plugin which will contribute to the API extension point. Here is the associated workflow for a problem solving execution :

* Creating a project
* Creating a solver file
* Creating an object that is in charge of executing the solver file with provided input

## ILanguageManager

A language manager provides required features for supporting a language in Jammy. In order to do so, the following [ILanguageManager](http://faylixe.github.io/review.classdesign.jammy/javadoc/review/classdesign/jammy/addons/ILanguageManager.html) interface should be implemented :

![ILanguageManager](https://github.com/Faylixe/review.classdesign.jammy/blob/master/documentation/ilanguagemanager.png?raw=true)

As you can see, three methods are defined :

* A method that is in charge of creating a valid [IProject](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fcore%2Fresources%2FIProject.html) instance, this project is specific to a given round.
* A method that is in charge of creating a valid [IFile](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fcore%2Fresources%2FIFile.html) instance, this file will correspond to the solver source file, user should work on.
* A method for creating an [ISolverRunner](http://faylixe.github.io/review.classdesign.jammy/javadoc/review/classdesign/jammy/addons/ISolverRunner.html) object.

## ISolverRunner

[ISolverRunner](http://faylixe.github.io/review.classdesign.jammy/javadoc/review/classdesign/jammy/addons/ISolverRunner.html) interface is used in order to manage solver execution, it consists in a method that starts the solver file, for a given input. And a boolean method that indicates if the execution is terminated or not.

![ISolverRunner](https://github.com/Faylixe/review.classdesign.jammy/blob/master/documentation/isolverrunner.png?raw=true)

## Extension point

Associated OSGi extension point, consists in providing a valid ILanguageManager implementation, and a language name.

# Process based addon

Adding a language to Jammy can be done in two ways :

* Integrating any Eclipse API
* Implementing a simple process based language execution

For example, Python language could be integrated through PyDev plugin, or by simply running Python binary through command line.