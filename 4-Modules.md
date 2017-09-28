# THIS IS STILL BEING WORKED ON!

## Module Groups

In ModFrame modules are group by a parent folder, its main purpose is to ensure you can group core functionality that might require Models or caches being used in multiple modules that deal with similar functionality.

### Module Group Structure

A ModFrame module group should consist of the following structure:-


```
Modules\
         GroupName\
                    moduleName1\
                    moduleName2\
                    moduleName3\                                                   
```

## Modules Folder

The Modules folder consists of a group layer which then holds the individual modules themselves.

A module folder is designed to be used to develop your core functionality for your website or API's.

<br />

### Module Structure

A ModFrame module should consist of the following structure:-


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


**Controllers:** The location where the MVC controllers are stored for a module.

**CSS:** The location where all the custom styles are stored for a module.

**Files:** The location where any files required in the module are placed i.e. images etc.

**Includes:** The location where all the CSS and JS HTML includes are stored for a module.

**JS:** The location where all the custom scripts are stored for a module.

**Models:** The locations where all the models can be stored for a module.

**Views:** The location where all the ".cshtml" view files are stored for a module.

**Plugins.json:** The file where any NPM and Bower plugin requirements are defined for a module.


<br />

