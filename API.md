### API

```
POST: api/cluster/[incoming | outgoing]
{
    id: 'stationID'
    lat: 123,
    lng: 123,
    blocksize: 123,
    filter: {
        date: [from, to]
        years: [year1, year2, ...]
        time: [[from, to], [from, to] ... ]
    }
}
```