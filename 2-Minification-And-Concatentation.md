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

coming soon.