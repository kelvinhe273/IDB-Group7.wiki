# Front-end		
## Bootstrap
We made heavy use of the bootstrap framework in order to help organize the layout of all our html pages. We used the navbar tool on each of the html pages to create the navigation well. We used the Jumbotron and container bootstrap classes to to hold large bits of information in one section of the page. For example, in the company pages, we used a Jumbotron to hold the company graph as well as information about the companies stocks. We also made heavy use of the grid system that is used within the bootstrap framework. This made it easy to display relevant information in a table like manner without having the grid lines of an actual table. All these tools helped enable us to display a nice looking graphical user interface on various sized screens.
	
# Back-end	
##DigitalOcaen
DigitalOcean is a cloud infrastructure provider. As part of the github student pack, our team was able to get 50$ of credit. DigitalOcean's servers only use SSD's, no spinning disks. We first decided to get a 40$ one month subscription to a server which has 4GB of memory, and 60GB of storage. However, after an incident where one of our team members deleted the whole server by mistake, we decided to downgrade to what is now our current setup,  a 20$ server which has 2GB memory and 40GB of SSD storage. DigitalOcean provides an amazing interface, their website is interactive in a way that shows their mastery of front end development.

## Flask	
To set up Flask and our server, we first followed the guide that our TA Aseal Yousuf (aseal134) put up on a Canvas discussion. We followed along in the guide after we set up DigitalOcean and basically installed a bunch of dependencies such as libapache2, python-pip, virtualenv, and Flask. Before we installed Flask, we had to make directories located in the /var/www/ which hosted our app called "DowningJones." Inside "DowningJones" we had a directory named "static," which held all our images and our css stylesheets. We also had a templates directory that held all our html pages that we created to display our web application.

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
To embed images to our web application, we took advantage of the built in `<img>` tag. This allows you to choose a source file or url to display the image using `<img src="URL OR FILE PATH/NAME">`. Our directories were set up using the built in "static" folder that Flask has and putting our images there. Our basic file pathing to our images was `"static/IMAGE_NAME_HERE.imagetype"`.