## Global Module
ModFrame has its own global module which is located in **"ModFrame\global"**. 

The structure of this module is exactly like a normal module but any includes are included throughout all layouts and modules. 

<br />

### Controllers

By Default ModFrame defines a global controller in its **"ModFrame\global\controllers\Core.cs"** file which can then be inherited and used generically, by doing this any action filters applied to the global controller will then be inherited to all module controllers throughout ModFrame. 

<br />

### Views

It is also possible to use the global views folder for any kind of global partial views you might want to use in multiple layouts and modules. This can be done by using the **GlobalView()** function to pull in any global .cshtml files.

<br />

#### Normal GlobalView Example

```cshtml
@*Imports the .cshtml file in the global views directory *@
@Html.GlobalView(".cshtml file here")
```
<br />

#### Model GlobalView Example

```cshtml
@*Imports the .cshtml file in the global views directory *@
@Html.GlobalView(".cshtml file here", Model)
```