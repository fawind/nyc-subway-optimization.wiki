### API

```
POST: api/cluster
    -> {id: 123, lat: 123, lng: 123}
    <- [{lat: 123, lng: 123, count: 3}, {}, {}, ...]
```

```
POST: api/cluster-stations
    -> {id: 123, lat: 123, lng: 123}
    <- [{lat: 123, lng: 123, count: 3, station: true}, {}, {}, ...]
```