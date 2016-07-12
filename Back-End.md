# Back end	
## Dependencies
To set up the server, our team member that was responsible for setting up the back end followed the comprehensive guide provided to our class by the Teachers assistant, Mr. Aseal Yousuf (git id: aseal134) on a discussion post on the class tracker website Canvas. Since that guide was provided to us through a private channel, we unfortunately cannot share it. However, we will try to explain the steps taken to set up the server. We followed along in the guide after we set up DigitalOcean and basically installed the following dependencies: libapache2, python-pip, python3-pip virtualenv, Flask, Flask-SQLAlchemy, Flask-Testing, pylint, coverage, postgresql and postgresql-contrib. by using the commands:
```
apt-get update
apt-get upgarde
apt-get install postgresql postgresql-contrib
```
of course the last command is the one used to download the software, the first two are used to re-synchronize the package index files from the their sources and actually install newer versions of the packages you have respectively.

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
Moreover, WSGI can be enabled by running the following command with root privileges:
```
a2enmod wsgi
```

## Flask	
Before installing, the dependencies and directories listed previously should be set up correctly or else Flask will not run properly. The Document root for the FlaskApp is at '/var/www/FlaskApp' this directory however only has the WSGI file and another directory named 'DowningJones'. Inside 'DowningJones' we had a directory named "static," which held all our images and our css stylesheets. We also had a templates directory that held all our html pages that we created to display our web application.

## Apache
Apache is the world's most used web server software. We decided to use it to host the web server, since a few of our team members have experience with it. It was already installed on the server when we set it up, so installation wasn't a problem. Apache is simple to use as long as it's set up correctly, it has a nice error logging features, by storing logs of all errors generated and all access requests. Apache uses .conf files to save the machine name, the configuration file looks like:
```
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

While outside any virtual host blocks the following lines exist, setting the localhost and the documentroot:
```
ServerName localhost
DocumentRoot /var/www/FlaskApp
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