## The Testing Server
In order not to mess with the production website, we opted to set up an new server to test all of our new features on. Also, we were required by the project specifications not to update the production website before receiving the grades for the work implemented the week before. For the reasons listed, we chose to acquire a new machine instead of setting up a new Apache instance in the production in order to keep the two environments (test and production) as separate as possible and to have any dependencies between the two at all. Also, as a team of six students who all have acquired the Github student pack which provides each of us with $50 of credit to be used on Digital Ocean (see [Digital Ocean](https://github.com/kelvinhe273/IDB-Group7/wiki/Hosting#digital-ocean)). In addition, a new domain was created on Namecheap which allows students to create a domain for free. A new machine was set up with the same settings as the production machine as to keep them as similar environments as possible, to see how the production machine was set up see [here](https://github.com/kelvinhe273/IDB-Group7/wiki/Tools#back-end).

The new machine has the IP address: 45.55.243.249, with the domain name conveniently named: [testdowningjones.me](http://testdowningjones.me)

## Testing on local machines
Since we were working on multiple branches that do not merge since each have diffrent versions of files. We set up a script that mimics our run harness, but reload everytime a page is refreshed, while the run.py file (production run) looks like this:
```
from __init__ import app

if __name__ == "__main__" :
	app.run()
```
dev.py, which is the developer version of the run harness changed the last line to be:
```
app.run(use_reloader=True, debug=True)
```

By running local versions of the server, we could all work on our own branches then merge back to the dev branch every time a merge is needed. The only downside to this implementation is that we couldn't run our changes on other devices to test them on, mainly we couldn't see how our changes affect viewing and running on mobile devices, unless we push to the test server and run the new code. To overcome this challenge, we made the front end team work on the same screen and use the same branch, and ran the test server on their branch, since no one else needed to test their code on the test server.