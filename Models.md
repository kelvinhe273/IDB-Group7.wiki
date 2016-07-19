The models are represented with the following UML:                             
![](http://yuml.me/86632de4)


ONE-ONE relationship between: 
* Company-Currency 
* Company-Stock_Exchange 
* Company-Location
* Currency-Stock_Exchange
* Currency-Location
* Location-Stock_Exchange
Between Stock Markets, Locations, and Currencies, they each have a one to one relationship with one another. However, Companies have a many to one relationship with Stock Markets, Locations, and Currencies.