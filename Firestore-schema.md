## Firestore data format
Top level item (airspace) is a collection of documents.
Documents can have sub collections of other documents (eg. 24h-history, 30d-history).
Values like CO2t and distanceKm are fields inside a document.


```json
{
    "airspace":{
        "1h-history":{
            "CO2t":10, 
            "distanceKm": 34,
            "timestamp":"2022-05-09-13-55"
        },
        "6h-history":{
            "CO2t":10, 
            "distanceKm": 34,
            "timestamp":"2022-05-09-13-55"
        },
        "24h-history":{
            "CO2t":10, 
            "distanceKm": 34,
            "timestamp":"2022-05-09-13-55",
            "5m-bucket":{
                "2022-05-04-16-50":{
                    "CO2t":10, 
                    "distanceKm": 34,
                    "startTime":"2022-05-09-13-55"
                },
                "2022-05-04-16-55":{
                    "CO2t":10, 
                    "distanceKm": 34,
                    "startTime":"2022-05-09-13-55"
                }
            }
        },
        "5m-history":{
            "CO2t":10, 
            "distanceKm": 34,
            "startTime":"2022-05-09-13-55"
        },
        "30d-history":{
            "1d-bucket":{
                "2022-05-09":{
                    "CO2t":10, 
                    "distanceKm": 34,
                    "startTime":"2022-05-09"
                },
                "2022-05-10":{
                    "CO2t":10, 
                    "distanceKm": 34,
                    "startTime":"2022-05-10"
                }
            },
            "1h_bucket":{
                "2022-05-09-14":{
                    "CO2t":10, 
                    "distanceKm": 34,
                    "startTime":"2022-05-09-13"
                },
                "2022-05-09-15":{
                    "CO2t":10, 
                    "distanceKm": 34,
                    "startTime":"2022-05-09-14"
                }
            }
        },
        "aircraft-list":{
            "timestamp": "2022-05-04-15-04",
            "icao24":[
                "123456",
                "sd3hf3",
                "3hf034"
            ]
        }

    }
}
```