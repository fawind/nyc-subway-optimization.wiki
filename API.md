### API

```Javascript
POST: api/cluster/[incoming|outgoing]
{
    id: 'stationID'
    lat: 123,
    lng: 123,
    blocksize: 123,
    box: [topLeft, bottomRight],
    filter: {
        date: [from, to]
        years: [year1, year2, ...]
        time: [[from, to], [from, to] ... ]
    }
}
```

**More specific definitions**
```Javascript
topLeft|bottomRight = {
    lat: 40.23523,
    lng: -70.234232
}
```

`from|to is integer-value between 0 and 24`

`year is integer-value between 2010 and 2014` (because of the given data)

`date is standard JS-date format`