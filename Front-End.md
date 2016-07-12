# Front end
## File Organization
The document root for the server is in '/var/www/FlaskApp/DowningJones'. All of the files are either in /templates or /static. /templates has all the html files, while /static has everything else, which are the scripts, css files and images.

## Bootstrap
Bootstrap is an html, css, javascript framework that can be used as the basis for creating web sites or web applications. We made heavy use of the bootstrap framework in order to help organize the layout of all our html pages. We used the navbar tool on each of the html pages to create the navigation well. We used the Jumbotron and container bootstrap classes to to hold large bits of information in one section of the page. For example, in the company pages, we used a Jumbotron to hold the company graph as well as information about the companies stocks. We also made heavy use of the grid system that is used within the bootstrap framework. This made it easy to display relevant information in a table like manner without having the grid lines of an actual table. All these tools helped enable us to display a nice looking graphical user interface on various sized screens. 
Moreover, the carousel on the main (index) page of the website was from Bootstrap. [Getting Started With BootStrap](http://getbootstrap.com/getting-started/). Lastly, starting with Bootstrap3, which is the version being used for this project. Bootstrap's libraries can be set to be compatible with mobile devices with only one line of code:
```
<meta name="viewport" content="width=device-width, initial-scale=1">
```
This line of code won't make pictures or other elements pan well for mobile. However, it will ensure proper rendering and touch zooming work without any problems (as far as we know). This line should be included in the head of all html files. Or as described in the next section, it can be included in a global html file.

##HTML Files
To condense the amount of code used, all of the layout html code was put into a single html file named [layout.html](https://github.com/kelvinhe273/IDB-Group7/blob/server/FlaskApp/DowningJones/templates/layout.html). This file is then included in all html files (that wish to include it) by having the files structured like this:

Layout.html:
```
<!DOCTYPE html>
html code here
{% block body %}{% endblock %}
```
and whichever file that wants to include layout.html should be like this:
```
{% extends "layout.html" %}
{% block body %}
html code here
{% endblock %}
```
This little trick has saved us tons of code writing and maintenance by centralizing many of the stylization options in one place. Since many of these options should be the same for all pages (or most of them on the website). Options like background images and color schemes.

To 