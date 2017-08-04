## How Do Files Get Exported?

Modframe uses gulp file watchers and various gulp tasks to automate the process of minification and concatenation of all CSS and JS files in the Layouts, Modules and global folders, all the exported CSS and JS files are then placed into the “www\components” folder. 

<br />

### Single Folder Example

Exported CSS and JS files are grouped via their original corresponding folder locations in the project. 

```
Original location: 
                   layouts\default\css\styles1.css
                   layouts\default\css\styles2.css
Exported Location: 
                   www\Components\layouts\default\css\min.css
```

<br />

### Multiple Folder Example

It is also possible to create sub exported folder groups within that original folder location.
```
Original locations: 
                    layouts\default\css\abc\styles.css
                    layouts\default\css\styles1.css 
Exported Locations: 
                    www\components\layouts\default\css\min.css
                    www\components\layouts\default\css\abc\min.css
```
<br />

## The Gulp Tasks

ModFrame uses many different Gulp tasks to automate various different tasks in the project but there are only four main gulp tasks which it uses to build, clean and export the minified and concatenated CSS and JS files. The four gulp tasks are automatically linked up to the project startup, build and cleaning process in Visual Studio when the project loads. These hooks can be found at the top of the **gulpfile.js** which is located in the root of the project directory.

<br />

### 0-run-and-clean Task

This task is a combination of the “1-run” and “3-clean-all” tasks which run after each other by doing the task “3-clean-all” first and then the task “1-run”.

<br />
 
### 1-run Task

This task ensures the “plugin\external” folder is in sync with its copy in the exported directory and that fresh versions of the minified and concatenated CSS and JS files are built and exported for the layouts, modules, "plugin\personal" and global folders.

<br />

### 2-start-watchers Task

This task starts up the layouts, modules, plugin and global gulp file watchers to ensure any modifications, additions or deletions get instantly represented in the exported directory for on the fly changes.

<br />

### 3-clean-all Task

This task checks any old files and folders that are not required anymore in the exported directory are removed. 