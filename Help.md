# Usage: 
`menugenerator [options]`

>Options:  
> -h , --help: print this message  
> -d , --dumpconfig: print the configuration file used for process   
> -g , --generate: generate the menu with default options  
> -i , --icon: use icon in menu  
> -p , --pipe: print the generated menu to stdout  
> -w <windowmanager> , --wm=<windowmanager>: generate the menu for the window manager specified 
   
>Supported Window Manager - Value to use:  
> Fluxbox: fluxbox  
> JWM: jwm  
> Openbox: openbox  


Author: Black_Codec  
Site: <http://www.underatrain.it/>  
Repository: <https://github.com/BlackCodec/MenuGenerator>  

## Examples:
Create a pipe menu with icon for jwm:  
` menugenerator -p -i -w jwm -g`


# The configuration file:

$HOME/.config/menugenerator/configuration  
 
>  'Directory':'~/.config/menugenerator/', <-- the directory where is configuration file  
  
>  'Icon':{  
>    'Size':None, <-- Icon size, if supported, to use  
>    'Theme':None, <-- Icon theme to use  
>    'Extensions':['png','svg','xpm'] <-- supported icon extension, fluxbox not support svg, so remove it  
>  },  
  
>  'Categories':[ <-- Categories in menu  
>     {  
>       'name':'Accessories', <-- name in xdg menu  
>       'display':'Accessori',  <-- name to display in final menu output  
>       'icon': None <-- icon to use for this category  
>     },  
>     {'name':'Graphics','display':'Grafica', 'icon': None},  
>     {'name':'Internet','display':'Internet', 'icon': None},  
>     {'name':'Multimedia','display':'Multimedia', 'icon': None},  
>     {'name':'Office','display':'Ufficio', 'icon': None},  
>     {'name':'System','display':'Sistema', 'icon': None}  
>  ],

>  'Menu':{  
>    'DefaultVM' : 'fluxbox', <-- if not specify by wm param use this syntax  
>    'File':'/etc/xdg/menus/lxde-applications.menu', <-- xdg-menu file, make sure that the file exist  
>    'UseGenericName':False, <-- Use generic name instead of name of apps  
>    'UseIcon':True, <-- Use icon or not  
>    'Piped':True <-- build a piped menu  
>  }  

