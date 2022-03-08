# Manipulate location data
## Update location point
```
update "FlyingSites"
set point = ST_SetSRID(ST_MakePoint(9.7243166, 49.9896976), 4326)
where "shortName" = 'MAEUSBERG'
```
