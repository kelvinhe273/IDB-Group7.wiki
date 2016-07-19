## Search Route
We obtained the input from the search box by obtaining the url in our layout.html. We used a split method on the     url to get the serach string:
  
    url = request.form['url']
    thisString = url.split('=')

From that we took care of all the and/or functionality inside of our route for search before we sent it to search.html for the template to be rendered
### AND
For and we queried all of our tables for the search string provided and put any rows that matched the criteria of the search string into a list to be rendered in the search.html template. We had 4four different models so we needed four different queries to send into search.html. When querying we made use of the filter and or_ method to search through every column and filter out any rows that did not match our search criteria.

    search_queryand1 = Location.query.filter(or_(Location.name.contains(andqueries[0]),Location.iso.contains(andqueries[0]),  Location.capital.contains(andqueries[0]),Location.gdp.contains(andqueries[0]),Location.currency.contains(andqueries[0]), Location.location_exchange.contains(andqueries[0])))
    search_queryand2 = Exchange.query.filter(or_(Exchange.exchange.contains(andqueries[0]),Exchange.name.contains(andqueries[0]),Exchange.market_cap_exchange.contains(andqueries[0]),Exchange.currency.contains(andqueries[0]),Exchange.location.contains(andqueries[0])))
    search_queryand3 = Currency.query.filter(or_(Currency.name.contains(andqueries[0]),Currency.currency.contains(andqueries[0]),Currency.locations.contains(andqueries[0]),Currency.exchanges.contains(andqueries[0]), Currency.exchange_rate.contains(andqueries[0])))
    search_queryand4 = Company.query.filter(or_(Company.symbol.contains(andqueries[0]),Company.name.contains(andqueries[0]),Company.exchange.contains(andqueries[0]),Company.currency.contains(andqueries[0]),Company.location.contains(andqueries[0]),Company.open_price.contains(andqueries[0]),Company.previous_price.contains(andqueries[0]),Company.percent_change.contains(andqueries[0]),Company.year_high.contains(andqueries[0]),Company.ask_price.contains(andqueries[0]),Company.eps.contains(andqueries[0]),Company.peg.contains(andqueries[0]),Company.percent_change_fifty.contains(andqueries[0]),Company.volume.contains(andqueries[0]),Company.avg_volume.contains(andqueries[0]),Company.market_cap.contains(andqueries[0])))

If the there was a match in the From that we sent in search_queryand(1-4) to render the tables of possible search results for AND of each model. 

## OR
For or we had to chop up the search string to see if any of the values in that string matched anything in our models. To do this, we split up the search string(thisString) and appended each new index to the string hackString. We set this hackString to a string called queries.

    for x in thisString:
      hackString += thisString[index]
      index = index + 1
    hackString = hackString.split(" ")
    queries = hackString

With the queries string, we looped over it and queried every table searching for for a match in that row for that specific index in the queries array. We used the same approach as and, making use of filter and or_ to look for a match in all the columns of each row.

    for i in queries:
      search_queryor1 += Location.query.filter(or_(Location.name.contains(queries[index2]),Location.iso.contains(queries[index2]), Location.capital.contains(queries[index2]),Location.gdp.contains(queries[index2]),Location.currency.contains(queries[index2]), Location.location_exchange.contains(queries[index2])))
      search_queryor2 += Exchange.query.filter(or_(Exchange.exchange.contains(queries[index2]),Exchange.name.contains(queries[index2]),Exchange.market_cap_exchange.contains(queries[index2]),Exchange.currency.contains(queries[index2]),Exchange.location.contains(queries[index2])))
      search_queryor3 += Currency.query.filter(or_(Currency.name.contains(queries[index2]),Currency.currency.contains(queries[index2]),Currency.locations.contains(queries[index2]),Currency.exchanges.contains(queries[index2]), Currency.exchange_rate.contains(queries[index2])))
      search_queryor4 += Company.query.filter(or_(Company.symbol.contains(queries[index2]),Company.name.contains(queries[index2]),Company.exchange.contains(queries[index2]),Company.currency.contains(queries[index2]),Company.location.contains(queries[index2]),Company.open_price.contains(queries[index2]),Company.previous_price.contains(queries[index2]),Company.percent_change.contains(queries[index2]),Company.year_high.contains(queries[index2]),Company.ask_price.contains(queries[index2]),Company.eps.contains(queries[index2]),Company.peg.contains(queries[index2]),Company.percent_change_fifty.contains(queries[index2]),Company.volume.contains(queries[index2]),Company.avg_volume.contains(queries[index2]),Company.market_cap.contains(queries[index2])))
      index2 = index2 + 1

If there was match between the query and search index then we append that row to a  search_queryor(1-4) list to send into search.html to be rendered.

## Render Template
to render the template, we sent in all lists that held the matching rows of each table to search.html

    return render_template('search.html', queries = queries, queriesand1 = search_queryand1, queriesand2 = search_queryand2, queriesand3 = search_queryand3, queriesand4 = search_queryand4, queriesor1 = search_queryor1, queriesor2= search_queryor2, queriesor3 =search_queryor3, queriesor4 = search_queryor4 ,title="Search")


## HTML
We displayed the search string that was typed in by the user using a javascript append method. We had it displayed depending on whether it was and/or search.

    <h1 class = "and" style ="text-align:center;"> Search For AND: </h1>
                {% for query in queries %}
                <script>
                $( ".and" ).append( "<strong>{{query}}</strong" );
                </script>
                {% endfor %}

To display the tables for and/or we looped over the values that were passed in that held the matching rows for the search. Inside the loop we created the table to display all of the matches. For example, this is the Location search results table that is created:

    {% if queriesand1 %}
                <div class="row" style="padding:30px">
                    <div class="col-md-4 col-xs-4"></div>
                        <div class="col-md-4 col-xs-4" style="text-align: center">
                            <h1 style = "font-weight : bold">Location</h1>
                        </div>
                    </div>
                    <div class="table-responsive"> 
                        <table id="locationtable" class="table table-hover table-striped table-responsive table-bordered">
                            <thead>
                                <tr>
                                    <th id="name">Name</th>
                                    <th id="symbol">Symbol</th>
                                    <th id="exchange">Capital</th>
                                    <th id="currency">GDP</th>
                                    <th id="location">Currency</th>
                                    <th id="location">Excahnge</th>
                                </tr>
                            </thead>
                            <tbody>
                                {% for query in queriesand1 %}
                                <tr>
                                    <td><a href="/locations/{{query.rowid}}">{{ query.name }}</a></td>
                                    <td>{{ query.iso }}</td>
                                    <td>{{ query.capital}}</td>
                                    <td>{{ query.gdp}}</td>
                                    <!-- fix this sal hardcode this like the other table-->
                                    <td><a href="/currencies/{{query.rowid}}">{{ query.currency}}</a></td>
                                    <td><a href="/stockmarkets/{{query.rowid}}">{{ query.location_exchange}}</a></td>
                                </tr>
                                {% endfor %}
                            </tbody>
                        </table>
                    </div>
                </div> 
                {% endif %}



## Javascript

We displayed the AND and OR searches on separate tabs. The AND search is the first search displayed. If the user clicks on the OR tab or back to the AND tab, then the browser will stop to take action for the clicked anchor. It will then get the displaying tab content jQuery selector. Then the tab that has the active class will have its active class removed, and the tab that was clicked will now have an active class added to it. The previous tab's content will be hidden, and the the tab that was clicked will now be active and display its content.

    <script>
    $(document).ready(function() {
        $('.nav-tabs > li > a').click(function(event){
        event.preventDefault();
        
        //get displaying tab content jQuery selector
        var active_tab_selector = $('.nav-tabs > li.active > a').attr('href');                  
                    
        //find actived navigation and remove 'active' css
        var actived_nav = $('.nav-tabs > li.active');
        actived_nav.removeClass('active');
                    
        //add 'active' css into clicked navigation
        $(this).parents('li').addClass('active');
                    
        //hide displaying tab content
        $(active_tab_selector).removeClass('active');
        $(active_tab_selector).addClass('hide');
                    
        //show target tab content
        var target_tab_selector = $(this).attr('href');
        $(target_tab_selector).removeClass('hide');
        $(target_tab_selector).addClass('active');
         });
      });
    </script>

