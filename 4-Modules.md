# THIS IS STILL BEING WORKED ON!


## Modules Folder

The Modules folder is where all module groups are stored within ModFrame, its main purpose is to allow functionality in MVC to be separated into a self-contained layer. The Modules folder consists of a group layer which then holds the individual modules themselves, this was done to ensure you can group core functionality that might require Models or caches being used in multiple modules that deal with similar functionality.


<br />

## Structure

A ModFrame module group should consist of the following structure:-


```
Modules\
         GroupName\
                    moduleName\                    
                                controllers\*.cs
                                css\*.css
                                files\**
		                includes\
			                  header\*.cshtml
			                  footer\*.cshtml
		                js\*.js
                                models\*.cs (optional)
		                views\*.cshtml
                                plugins.json
```

<br />

The following is a brief description of what is required from each of the folders and files above:-


**Controllers:** The location where all the MVC controllers are stored.

**CSS:** The location where all the custom styles are stored.


**Files:** The location where any files required in the module are placed i.e. images etc.

**Includes:** The location where all the CSS and JS HTML includes are stored.

**JS:** The location where all the custom scripts are stored.

**Models:** The locations where all the models can be stored.

**Views:** The location where all the ".cshtml" view files are stored.

**Plugins.json:** The file where any NPM and Bower plugin requirements are defined.


<br />

