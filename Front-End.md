# Front end

## Bootstrap
Bootstrap is an HTML, CSS, Javascript framework that can be used as the basis for creating web sites or web applications. We made heavy use of the bootstrap framework in order to help organize the layout of all our html pages. We used the navbar tool on each of the HTML pages to navigate between pages more easily. In addition, we used the BootStrap libraries to include a carousel on the splash page. For the carousel, we added multiple pictures to the carousel, a left previous control arrow and right next control arrow. A Jumbotron and container BootStrap classes were used to to hold large bits of information in one section of the page. For example, in the company pages, we used a Jumbotron to hold the company graph as well as information about the companies stocks. We also made heavy use of the grid system that is used within the bootstrap framework. This made it easy to display relevant information in a table like manner without having the grid lines of an actual table. All these tools helped enable us to display a nice looking graphical user interface on various sized screens. 
Moreover, the carousel on the main (index) page of the website was from Bootstrap. [Getting Started With BootStrap](http://getbootstrap.com/getting-started/). Lastly, starting with Bootstrap3, which is the version being used for this project. Bootstrap's libraries can be set to be compatible with mobile devices with only one line of code:
```
<meta name="viewport" content="width=device-width, initial-scale=1">
```
This line of code won't make pictures or other elements pan well for mobile. However, it will ensure proper rendering and touch zooming work without any problems (as far as we know). This line should be included in the head of all html files. Or as described in the next section, it can be included in a global HTML file.

For phase 2 of the project, we needed to add pagination to the tables. We imported the BootStrap dataTable library, and it pretty much did the work for us. To handle the searching and sorting of the data tables, the following code was added:

```
<script>
  $(document).ready(function() {
      $('#locationtable').DataTable();
  } );
</script>
```

Also, in phase 2 we decided to get rid of the use of the jumbotron for each of the team member's bio in the about page. Originally, we had the page formatted as a row with 3 pictures, the next row with 3 jumbotrons containing bios, next row with 3 pictures, and last row with 3 jumbotrons containing bios. When the window size would shrink, all of the jumbotrons would shrink along with it and would end up as skinny long rectangles. Additionally, the same thing would happen on the mobile version of the website because of the smaller screen size. After changing this, when the screen would shrink as well as on the mobile screen, the picture and description of the following team member would be right after the one before it. Now there are only 2 rows with 3 separate columns to display each member's picture and bio. 

We also got rid of the jumbotrons for each of the model templates. Instead, we used the panel class from BootStrap to create a panel-heading and a table that included all the attributes for that model.

Bootstap has some really good documentation, for table sorting, This[page](https://datatables.net/examples/advanced_init/) was heavily used.

##HTML Files
###Layout.html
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


Whenever a certain CSS needed to be overruled from what already exists in by layout.html or /static/style.css, the "!important" declaration needs to be appended or else the changes wouldn't be implemented.

### Dynamically creating pages
To dynamically fill the tables with all the data scraped, a [jinga template loop](http://jinja.pocoo.org/docs/dev/templates/) was written as such:
```
{% for location in locations %}
html code here
{% endfor %}
```

This is how a looped element is accessed, where ".iso" is an attribute in location:
```
<td>{{ location.iso }}</td>
```
This line would look at the database's "location" table with the and search for the "iso" column, then return that information.

To iterate over all of the rows, we included the loops to iterate over all the rows in the database to fill the table like so:


