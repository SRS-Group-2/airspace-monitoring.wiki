# API responses format:

## Aircraft info:
```json=
{
  	"icao24":"93hf83",
  	"manufacturer":"Cessna",
  	"model":"150G",
  	"registration":"N757F"
  	"serialnumber": "E-3121"
}
```

## Aircraft list:
```json=
{
    "timestamp": "2022-05-04-15-04",
    "icao24":[
    	"123456",
    	"sd3hf3",
    	"3hf034"
    ]
}
```

## Airspace history realtime:
### 24h
```json=
{
	"CO2t":10099, 
	"distanceKm": 342353,
    "timestamp":"2022-05-09-13-55"
}
```
### 6h
```json=
{
	"CO2t":1009, 
	"distanceKm": 34233,
    "timestamp":"2022-05-09-13-55"
}
```
### 1h
```json=
{
	"CO2t":100, 
	"distanceKm": 342,
    "timestamp":"2022-05-09-13-55"
}
```
## Airspace history
### res:1h
```json=
{
    "from":"2022-04-20-13",
    "to":"2022-05-20-15",
    "resolution":"hour",
    "history":{
	    "2022-05-09-14":{
	    	"CO2t":103, 
	    	"distanceKm": 3405,
	    	"startTime":"2022-05-09-13"
	    },
	    "2022-05-09-15":{
	    	"CO2t":112, 
	    	"distanceKm": 3234,
	    	"startTime":"2022-05-09-14"
	    }
    }
}
```
### res:1d
```json=
{
    "from":"2022-04-20",
    "to":"2022-05-20",
    "resolution":"day",
    "history":{
	    "2022-05-09":{
	        "CO2t":5093, 
	        "distanceKm": 47830,
	        "startTime":"2022-05-09"
	    },
	    "2022-05-10":{
	        "CO2t":5093, 
	        "distanceKm": 32934,
	        "startTime":"2022-05-10"
        }
    }
}
```

## Aircraft position:
```json=
{
	"icao24":"93hf83",
  	"lat":"46.5",
  	"lon":"78.9",
  	"timestamp: 12094759
}
```