## Idea

![Optimization Plan](http://i60.tinypic.com/j6r5lx.png)
![Optimization Plan 2](http://i57.tinypic.com/1zogej7.png)

## Outcome

A Table containing the edges which looks as follows.
```SQL
CREATE COLUMN TABLE "RIDE_EDGES" (
    LAT_OUT REAL,
    LNG_OUT REAL,
    STATION_OUT INTEGER,
    COUNTS INTEGER,
    LAT_IN REAL,
    LNG_IN REAL,
    STATION_IN INTEGER,
    DISTANCE REAL
);
```

It was aggregated based on a radius of 500m for each block. So we have a total of **540 1-squarekilometre blocks**. From those blocks we count the rides to every other block. *NB:* We also count the rides within the given block so we don´t loose any data in our **Data Transformation**.