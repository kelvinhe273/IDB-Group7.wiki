## Downing Jones API	
Our [Downing Jones API](http://docs.downingjones.apiary.io) is documented on [Apiary](https://apiary.io/) to let other software developers to use our data to develop their own software applications. We wanted to make our RESTful API as simple as possible so it could be quickly understood by developers and used as soon as possible. 

## RESTful API
Our API is divided into four resource groups, one for each model. Within each resource group, there is currently only one action. Each action includes one response from the server which includes a status code and a body. We only allow the GET request to our four models - stock exchanges, companies, locations, and currencies.

## Requests
### Stock Exchange Requests
![](http://i.imgur.com/QT49eus.png)
To obtain a specific stock exchange, request the URL: `http://downingjones.me/api/exchange/<exchange_id>`, where 'exchange_id' is a number. Requesting this will return a JSON body of information of a specific stock market exchange, something like this:

    {
        "currency": "CAD", 
        "id": 1, 
        "location": "Toronto, Canada", 
        "market_cap": "1,939 billion", 
        "name": "Toronto Stock Exchange", 
        "name_code": "TOR"
    }

### Company Requests
![](http://i.imgur.com/J4ftDJu.png)
To obtain a specific company, request the URL: `http://downingjones.me/api/company/<company_id>`, where 'company_id' is a number. Requesting this will return a JSON body of information of a specific company, something like this:
    
    {
        "ask_price": "0.270", 
        "avg_volume": "26811", 
        "days_range": "0.205 - 0.205", 
        "eps": "-0.320", 
        "exchange": "TOR", 
        "id": 1, 
        "location": "Toronto, Canada", 
        "market_cap": null, 
        "name": "RARE ELEMENT RESOURCES LTD", 
        "open_price": "0.205", 
        "peg": "0.000", 
        "percent_change": "+0.000%", 
        "percent_change_fifty": "-20.069%", 
        "percent_change_twohundred": "-50.749%", 
        "previous_price": "0.205", 
        "symbol": "RES.TO", 
        "volume": "500", 
        "year_high": "1.310"
    }


### Location Requests
![](http://i.imgur.com/5vGEAC2.png)
To obtain a specific location, request the URL: `http://downingjones.me/api/location/<location_id>`, where 'location_id' is a number. Requesting this will return a JSON body of information of a specific location, something like this:

    {
        "GDP": "1.827 trillion USD", 
        "capital": "Ottawa", 
        "currency": "CAD", 
        "id": 1, 
        "iso": "CA", 
        "location": "Toronto Stock Exchange", 
        "name": "Toronto, Canada"
    }

### Currencies Requests
![](http://i.imgur.com/zOL0MtP.png)
To obtain a list of all the currencies, request the URL: `http://downingjones.me/api/currencies/<currencies_id>`, this will return a JSON body of information of a specific currency, something like this:

    {
        "currency": "CAD", 
        "exchange_rate": 0.76, 
        "exchanges": "TOR", 
        "id": 1, 
        "locations": "Canada", 
        "name": "Canadian Dollar"
    }