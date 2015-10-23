# Addon API

Jammy provides an API for extending supported language. Such extension should be implemented in a dedicated Eclipse plugin which will contribute to the API extension point.

## ILanguageManager

A language manager provides required features for supporting a language in Jammy. In order to do so, the following ILanguageManager interface should be implemented :

![ILanguageManager](https://github.com/Faylixe/review.classdesign.jammy/blob/master/documentation/ilanguagemanager.png?raw=true)

As you can see, three methods are defined :

* A method that is in charge of creating a valid IProject instance, this project is specific to a given round.
* A method that is in charge of creating a valid IFile instance, this file will correspond to the solver source file, user should work on.
* A method for creating an ISolverRunner object.

## ISolverRunner

## Extension point

Associated OSGi extension point, consists in providing a valid ILanguageManager implementation, and a language name.

# Process based addon