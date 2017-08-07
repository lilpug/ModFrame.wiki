## Structure

The ModFrame environment is split into the following folders:

* layouts
* modules
* ModFrame\config 
* ModFrame\global 

<br />

The following is a brief summary of what each of these folders achieves in ModFrame:-

<br />

**Layouts:** This holds the different layout modules for the MVC project

**Modules:** This holds groups of modules that our MVC project is created from

**Config:** This holds our JSON configuration and C# representations that pull the data out of the JSON configuration file.

**Global:** This is a single module but everything in it is applied globally to all modules and layouts.

<br />

## The plugins folder

The plugins folder in the root directory stores additional JS and CSS files which might be required by your project, the folder itself has two main purposes, it allows you to create your own personalised plugin section and it allows you to add JS and CSS files which might not be within bower.

The plugins folder structure consists of the following:-
```
plugins\
         external\*.*
         personal\
                   {base personal plugin name}\js\*.js
                   {base personal plugin name}\css\*.css
```


#### plugins\external
All the content and folder structures inside this folder are synced directly to the "wwwroot\components\extra-plugins\n" folder.


#### plugins\personal
Holds additional sub directories which then contain the CSS and JS folders, by using this structure the files will be minified, concatenated and exported to the "wwwroot\components\extra-plugins\p" folder automatically by the Gulp tasks.

<br />

## The Includes Folder

The layouts, modules and the global folder all have the "includes" folder structure in ModFrame. 

This folder consists of the following structure:-
```
includes\
         header\*.cshtml
         footer\*.cshtml
```
All “*.cshtml” files are automatically pulled in by ModFrame at runtime to every page which renders views.

ModFrame uses the ViewData object to store flags that allow us to determine what page or layout is being used at runtime. By doing this we can then wrap our CSS and JS links to only specific pages or layouts.

In short within these “.cshtml” files and within either your **layout action filter** or **module controller action** a flag is set in the ViewData object to allow ModFrame to determine what links should be included in the current page load. 

<br />

### Example

**File:** Controllers\home.cs

```C#
public partial class HomeController : MyController
{   
    [Route("")]   
    public IActionResult Index()
    {
        //Sets the variable so the includes of css and js will pull through
        ViewData["homePage"] = true;
        
        return this.ModuleView("Examples", "MVC", "index.cshtml");        
    }    
}
```

**File:** Includes\header\default.cshtml

```C#
@if (ViewData["homePage"] != null)
{
    <link …… />
}
```

**File:** Includes\footer\default.cshtml
```C#
@if (ViewData["homePage"] != null)
{
    <script …… ></script>
}
```
