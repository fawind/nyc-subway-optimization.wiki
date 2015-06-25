# Backend and its Evolution (due to problems)
### Django and Python until Mid-Term
We started the whole project with a django-python backend and visualized data in order to evaluate its quality. Due to a dynamic attempt during the whole project we decided to go for a web app which would then send require a custom backend routing. Unfortunately the django-hana adapter didn´t work properly in the beginning so we had to do a few workarounds to get it all finally working. Further we had to use standard SQL-queries instead of django´s query language. This made it easier to change to flask later.

### Flask and Python to Node
So after mid-term presentations we built our second backend on Flask/FlaskRESTful and used Angular/Leaflet/d3.js for our Frontend. The connection to SAP HANA was based on pyhdb. Pyhdb had issues with streaming huge queries to HANA which was essential for our project. The clustering queries were - depending on the clustering size - extremely long. Due to this issue with pyhdb we felt forced to switch to node-hdb as it was not under development anymore but a seemingly more stable release. Also the possiblity to stream queries asynchronously to HANA felt much safer and stable for future queries and requirements. Node-hdb also gave us the chance to use stored Procedures.

### Node
Merging the whole project was an issue of a few hours. The node-implementation of the hdb-client felt better and there is even developers support. Though we quickly found out that the query-size is limited not only by the client-implementation of `python` or `node` but by the JDBC-middleware. Thus we still couldn´t handle queries which were bigger than `128kb`. With a 128kb query we are able to have rectangles with a size of 2.2 km^2 and an additional `from-to` filter.

We are not able to form an efficient query for `daytimes`. Our idea was to have four daytimes which are represented by hour-spans. The Problem here is that the function `hour(timestamp)` does not work efficiently. Same applies for the planned year-filter and the corresponding function `year(timestamp|date)`.

# SQL and HANA (Evolution of queries)
### Iterations through different approaches of querying the database most efficiently (clustering of outgoing rides defined by a stationary point)
**1.** Blended by HANAs performance we tried to use a loop in our backend and fired queries sequentially. This lead to huge performance problems so that we received our results for a 10x10 cluster on manhatten after **6 minutes**. It was obvious that this approach is dumb as the database´s optimizer doesn´t have a chance to improve the query really. 

**2.** Next we came up with a huge query which was hard to generate for each cluster-point. We basically had something like
```SQL
SELECT COUNT(ID) FROM NYCCAB.TRIP 
WHERE [Pickup Lat-Range] AND [Pickup Lng-Range] 
AND [Dropoff Lat-Range] AND [Dropoff Lng-Range] 
AND [optional filters]
```
Those cluster-pieces were put together by a `UNION ALL` statement. The same query as in **1** with the exact same result ran in around **15 seconds**. We then had a scaling problem described in **Backend** above. So we wanted to reduce the size of the query-string.

**3.** The idea was to build a temporary view to operate on. So we had something like `CREATE TEMPORARY VIEW ... [Pickup- Lat-Range] AND [Pickup Lng-Range] AND [optional filters]`. Then we ran our query, which was much smaller now, on this view. So we could use smaller clustering-sizes. The query was always a bit slower than **2** - probably because of `CREATE VIEW` and `DROP VIEW`. Further it is bad style to create views temporarily. So we thought of another idea.

**4.** On the research for a way to query *efficiently, without view and having a small query-string* we tried to use subqueries. The idea is quite similar to using views but works within one query and thus is better. 
```SQL
SELECT COUNT(ID) FROM(
    SELECT ID FROM NYCCAB.TRIP 
    WHERE [dropoff Lat-Range] AND [dropoff Lng-Range]
    UNION ALL
    SELECT ID FROM NYCCAB.TRIP
    WHERE ...)
WHERE [pickup Lat-Range] AND [pickup Lng-Range]
AND [optional filters]
GROUP BY [Unique identifiers for cluster e.g. midpoint]
```

### Metrics
```SQL
SELECT COUNT(ID) FROM NYCCAB.FARE WHERE ID < 10 AND hour(PICKUP_TIME) IN (0, 1, 2, 3, 4, 5, 6)
``` 
took around 3 minutes


```SQL
SELECT COUNT(ID) FROM NYCCAB.FARE WHERE ID < 10 AND year(PICKUP_TIME) IN (2010, 2011, 2012, 2013)
``` 
took around 1.5 minutes

- **Solution for the long year()-query is the following**
```SQL
SELECT COUNT(ID) FROM NYCCAB.FARE WHERE ID < 10 AND year(cast(PICKUP_TIME as DATE)) IN (2010, 2011, 2012, 2013)
```