# Front-end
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

	
# Back-end	
## Dependencies
To set up the server, our team member that was responsible for setting up the back end followed the comprehensive guide provided to our class by the Teachers assistant, Mr. Aseal Yousuf (git id: aseal134) on a discussion post on the class tracker website Canvas. Since that guide was provided to us through a private channel, we unfortunately cannot share it. However, we will try to explain the steps taken to set up the server. We followed along in the guide after we set up DigitalOcean and basically installed the following dependencies: libapache2, python-pip, python3-pip virtualenv, Flask, Flask-SQLAlchemy, Flask-Testing, pylint, coverage, postgresql and postgresql-contrib. by using the commands:
```
apt-get update
apt-get upgarde
apt-get install postgresql postgresql-contrib
```
off course the last command is the one used to download the software, the first two are used to re-synchronize the package index files from the their sources and actually install newer versions of the packages you have respectively.

##SSH Configuration
A small change was implemented to the ssh config file in '/etc/ssh/sshd_config', the following two lines were changed:
```
ClientAliveInterval 30
ClientAliveCountMax 99999
```
The first line allows up to 30 users to log into the machine at once, we as a team of six probably will never ssh from more than 10 sources as a max, but this number was arbitrarily set to avoid any possible problems in the future. While the second line is to ensure the connection doesn't max out, this line is very important since a lot of the time, our team tests things on our local machines while leaving the ssh connection open.

## WSGI
WSGI is the Web Server Gateway Interface. It is used to direct server traffic to the Flask Application. The WSGI  file exists in the '/var/www/FlaskApp' directory and mainly adds the system path to '/var/www/FlaskApp/' by using the following lines of code:
```
logging.basicConfig( stream = sys . stderr )
sys.path.insert ( 0 , "/var/www/FlaskApp/" )
from DowningJones import app as application
```
Moreover, WSGI can be enabled by running the following comming with root privilages:
```
a2enmod wsgi
```

## Flask	
Before we installed Flask, we had to make directories located in the dreictory '/var/www/' named FlaskApp which hosted our app named 'DowningJones' which is another directory, so the path becomes '/var/www/FlaskApp/DowningJones. Inside 'DowningJones' we had a directory named "static," which held all our images and our css stylesheets. We also had a templates directory that held all our html pages that we created to display our web application.

## Apache
Apache is the world's most used web server software. We decided to use it to host the web server, since a few of our team members have experience with it. It was already installed on the server when we set it up, so installation wasn't a problem. Apache is simple to use as long as it's set up correctly, it has a nice error logging features, by storing logs of all errors generated and all access requests. Apache uses .conf files to save the machine name, the configuration file looks like:
```html
<VirtualHost  *:80 >
        ServerName downingjones.me
        ServerAlias www.downingjones.me
        ServerAdmin downing@jones.com
        WSGIScriptAlias / /var/www/FlaskApp/flaskapp.wsgi
        <Directory /var/www/FlaskApp/DowningJones/>
                Order allow,deny
                Allow from all
        </Directory>
        Alias /static /var/www/FlaskApp/DowningJones/static
        <Directory /var/www/FlaskApp/DowningJones/static/>
                Order allow,deny
                Allow from all
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

with another virtual host block to allow the use of the www prefix:
```
<VirtualHost *:80 >
        ServerAlias www.testdowningjones.me
        Redirect permanent ^/(.*) http://testdowningjones.me/$1
</VirtualHost>
```

Per this implementation, a different block is needed for each domain or machine name in the domain. Only two of these were implemented, one for downingjone.me and the other for www.downingjones.me. To add more machine names just add another one of these blocks. Moreover, this implementation makes use of regex by telling the server to direct traffic to the correct website (without the www prefix), while still maintaing the desired file by capturing it with (.*). For more about regex check out this amazing [regex tutorial](http://regexone.com/).


##Routing to HTML through Flask
For our __init__.py we first had to import: 
    `from flask import Flask, render_template`
    
and set our app to initialize. To actually route the pages, we basically had to do:
   ```python
    @app.route ( '/' )
    def homepage ():
        return render_template('index.html')
   ```


`@app.route ( '/' )` or `@app.route ( '/index.html' )` basically sets the route that is taken after going to [downingjones.me](http://downingjones.me) to the correct url. 

We defined each function for each page we had. 
`return render_template('index.html')` returns the html page that we have in the template directory so the server knew which page to load.

## SQLAlchemy
Utilizing the SQLAlchemy framework we were able to create a relational representation of our data model with a python interface. SQLAlchemy provides both a sql interface as well as an object relational mapper that, when combined, provide a simple way to program with objects but be connected to a sql based db.
### Defining the models:
The SQLAlchemy framework provides methods for defining both relationships and attributes. We also define the __init__ and __repr__ methods to be able to create new instances as well as get string representations of the data.
``` python
class Company(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80))
    symbol = db.Column(db.String(80))
    location_id = db.Column(db.Integer, db.ForeignKey('location.id'))
    location = db.relationship('Location', uselist=False)
    exchange_id = db.Column(db.Integer, db.ForeignKey('exchange.id'))
    exchange = db.relationship('Exchange', uselist=False)
    currency_id = db.Column(db.Integer, db.ForeignKey('currency.id'))
    currency = db.relationship('Currency', uselist=False)

    def __init__(self, name, symbol, location, exchange, currency):
        self.name = name
        self.symbol = symbol
        self.location = location
        self.exchange = exchange
        self.currency = currency

    def __repr__(self):
        return '<Company %r>' % self.name
```

# Embedding media services		
## Images	
To embed images to our web application, we took advantage of the built in `<img>` tag. This allows you to choose a source file or url to display the image using `<img src="URL OR FILE PATH/NAME">`. Our directories were set up using the built in "static" folder that Flask has and putting our images there. Our basic file pathing to our images was `'static/IMAGE_NAME_HERE.imagetype'`.