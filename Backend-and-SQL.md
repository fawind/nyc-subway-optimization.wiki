# Backend and its Evolution (due to problems)
### Django and Python until Mid-Term
We started the whole project with a django-python backend and visualized data in order to evaluate its quality. Due to a dynamic attempt during the whole project we decided to go for a web app which would then send require a custom backend routing. Unfortunately the django-hana adapter didn´t work properly in the beginning so we had to do a few workarounds to get it all finally working. Further we had to use standard SQL-queries instead of django´s query language. This made it easier to change to flask later.

### Flask and Python to Node
So after mid-term presentations we built our second backend on Flask/FlaskRESTful and used Angular/Leaflet/d3.js for our Frontend. The connection to SAP HANA was based on pyhdb. Pyhdb had issues with streaming huge queries to HANA which was essential for our project. The clustering queries were - depending on the clustering size - extremely long. Due to this issue with pyhdb we felt forced to switch to node-hdb as it was not under development anymore but a seemingly more stable release. Also the possiblity to stream queries asynchronously to HANA felt much safer and stable for future queries and requirements. Node-hdb also gave us the chance to use stored Procedures.

### Node
Merging the whole project was an issue of a few hours. The node-implementation of the hdb-client felt better and there is even developers support. Though we quickly found out that the query-size is limited not only by the client-implementation of `python` or `node` but by the JDBC-middleware. Thus we still couldn´t handle queries which were bigger than `128kb`. With a 128kb query we are able to have rectangles with a size of 2.2 km^2 and an additional `from-to` filter.

We are not able to form an efficient query for `daytimes`. Our idea was to have four daytimes which are represented by hour-spans. The Problem here is that the function `hour(timestamp)` does not work efficiently. Same applies for the planned year-filter and the corresponding function `year(timestamp|date)`.


**Metrics**
* `SELECT COUNT(ID) FROM NYCCAB.FARE WHERE ID < 10 AND hour(PICKUP_TIME) IN (0, 1, 2, 3, 4, 5, 6)` took around 3 minutes
* `SELECT COUNT(ID) FROM NYCCAB.FARE WHERE ID < 10 AND year(PICKUP_TIME) IN (2010, 2011, 2012, 2013)` took around 1.5 minutes

# SQL and HANA (Evolution of queries)
### Iterations through different approaches of querying the database most efficiently
