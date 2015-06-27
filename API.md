### API

```Javascript
POST: api/cluster/[incoming|outgoing]
{
    station: stationData,
    blocksize: 123,
    box: boxData,
    filter: {
        date: timeSpan
        years: [year1, year2, ...]
        // time: [[from, to], [from, to] ... ]
    }
}
```

**More specific definitions**
```Javascript
stationData = {
    id: 4,
    lat: 123,
    lng: 123,
}

boxData = {
   topLeft: topLeftValue,
   bottomRight: bottomRightValue
}

[topLeft|bottomRight]Value = {
    lat: 40.23523,
    lng: -70.234232
}

date = {
    from: date,
    to: date
}
```

'time is left out right now'

`from|to is integer-value between 0 and 24`

`year is integer-value between 2010 and 2014` (because of the given data)

`date is standard JS-date format`