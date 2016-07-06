##Database Design
These are the models for our database design:
```
Models: Stock Exchanges, Companies, Currency, Location
Attributes: 
    * Stock Market / Exchange:
        Nasdaq
        New York Stock Exchange
        American Stock Exchange
        LSE
        FRA
        GER
        PAR
    * Company:
        type (public/private)
        Industry
        Symbol
        High
        Low
        PE
        PEG
        EPS
        Currency
        Stock Market
        Location
        total assets, revenue, exchange, last price, change/change percent, market cap, change YTD
    * Currency:
        USD
        Euro
        British Pound
    * Location:
        The United States
        Great Britain
        France
```
This model is represented with the following UML:
![](https://s32.postimg.org/95raqxe2t/Screenshot_2016_07_05_21_45_42.png)

As of version 1 of this project (total 3 versions will be developed), the UML is subject to change, although, most probably, only attributes, will be changed if any changes occur.

## Downing Jones API	
Our [Downing Jones API](http://docs.downingjones.apiary.io) is documented on [Apiary](https://apiary.io/) to let other software developers to use our data to develop their own software applications. We wanted to make our RESTful API as simple as possible so it could be quickly understood by developers and used as soon as possible. 

## RESTful API
Our API is divided into four resource groups, one for each model. Within each resource group, there is currently only one action. Each action includes one response from the server which includes a status code and a body. We only allow the GET request to our four models - stock exchanges, companies, locations, and currencies.

## Requests
### Stock Exchange Requests
![](http://i.imgur.com/EuhP61J.png)
To obtain a list of all the stock exchanges, request the URL: `http://downingjones.me/api/stockmarkets`, this will return a JSON body of information of all our stock market exchanges, something like this:

    {
        "exchanges": 
        [
            {
                "name": NASDAQ,
                "location": USA,
                "currency": US Dollars,
                "points": 4862.57,
                "change": +.041%
            },
            {
                "name": PAR,
                "location": France,
                "currency": Euro,
                "points": 32.15,
                "change": -2.46%
            },
            {
                "name": LSE,
                "location": Great Britain,
                "currency": Pound sterling,
                "points": 32.15,
                "change": -2.46%
            },
        ]            
    }

### Company Requests
![](http://i.imgur.com/v8ygxwB.png)
To obtain a list of all the stock companies, request the URL: `http://downingjones.me/api/companies`, this will return a JSON body of information of all our stock market companies, something like this:

    {
        "companies": 
        [
            {
                "name": Yahoo,
                "symbol": YHOO,
                "stock_exchange": NASDAQ,
                "location": USA,
                "currency": US Dollars
            },
            {
                "name": Company 2,
                "symbol": COM2,
                "stock_exchange": PAR,
                "location": France,
                "currency": Euro
            },
            {
                "name": Company 3,
                "symbol": COM3,
                "stock_exchange": LSE,
                "location": Great Britain,
                "currency": Pound sterling
            },
        ]            
    }


### Location Requests
![](http://i.imgur.com/5Ca3Q7s.png)
To obtain a list of all the locations, request the URL: `http://downingjones.me/api/locations`, this will return a JSON body of information of all our locations, something like this:

    {
        "locations": 
        [
            {
                "location": USA,
                "capital": Washington, D.C.,
                "exchange": NASDAQ,
                "currency": US Dollars,
                "GDP (Nominal)": $18.558 trillion 
                
            },
            {
                "location": France,
                "capital": Paris,
                "exchange": PAR,
                "currency": Euro,
                "GDP (Nominal)": $2.647 trillion
            },
            {
                "location": United Kingdom,
                "capital": London,
                "exchange": LSE,
                "currency": Pound sterling,
                "GDP (Nominal)": $2.849 trillion
            },
        ]            
    }

### Currencies Requests
![](http://i.imgur.com/6PADimy.png)
To obtain a list of all the currencies, request the URL: `http://downingjones.me/api/currencies`, this will return a JSON body of information of all our currencies, something like this:

    {
        "currencies": 
        [
            {
                "name": US Dollars,
                "currency code": USD
                "exchange": NASDAQ,
                "location": USA,
                "# of official users": 9
            },
            {
                "name": Euro,
                "currency code": EUR
                "exchange": PAR,
                "location": France,
                "# of official users": 19
            },            
            {
                "name": Pound sterling,
                "currency code": GBP,
                "exchange": LSE,
                "location": Great Britain,
                "# of official users": 1
            },
        ]            
    }