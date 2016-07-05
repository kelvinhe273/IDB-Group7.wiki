1. <a href="#name">Group Name</a>
2. <a href="#members">Group Members</a>

<a name="name"/>
### Group Name
IDB-Group 7
<a name="members"/>
### Group Members
Matthew Coleman, Jemin Shin, Saleh Alghusson, Nathan Adams, Sarah Jee, Kelvin He

## Introduction
### Problem
The problem with most stock information found online is that they only show detailed information for a single stock at a time. By using our database, a user can effectively analyze stock information displayed in tables, which shows multiple statistics of multiple stocks at a time. This reduces the need for a user to have 10 open tabs on their browser at a time and makes the comparison process easier for them.
### Usage
Our stock database can be used for a user to gather detailed information about a specific company, stock exchange, location, or currency. Having a full display of information in table formats allows for users to quickly make comparisons between multiple stocks. Having quick access to many pieces of information at a time is important to a user who participates in day-trading.

## Design
### RESTful API
Our RESTful API was created to let other software developers to use our data to develop their own software applications. We wanted to make our RESTful API as simple as possible so it could be quickly understood by developers and used as soon as possible. Our API is divided into four resource groups, one for each model. Within each resource group, there is currently only one action. Each action includes one response from the server which includes a status code and a body. For example, if the "Obtain a list of stock market exchanges" action is called, it will return a 200 status code as well as the JSON body of information of all our stock market exchanges. The query string would be [GET] http://downingjones.me/api/stockmarkets.

## Tools
### Front-end
-- Need J and Matt input
### Back-end
-- Need Sal, Nathan & Kelvin input
### Embedding media services
-- J and Matt

## Hosting
### Digital Ocean
