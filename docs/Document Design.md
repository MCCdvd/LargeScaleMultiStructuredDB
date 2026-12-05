# Design

## Order

```json

Order {
    "orderNumber":123 // numeric ID
    "customer": "Customer1" // Custmer ID
    "date": "2012-04-21T18:25:43+05:00" // date of order arrival
    "requestedPallets": 321
    "okProductsPallets": 123 // Pallets producted within acceptable limits
    "status": "Received" // "Waiting for materials" "Waiting for production" "In Production" "In Storage" "Sent"
    "outInternal" : 123 // number of pallets out of internal limits (for caching queries answer)
    "pallets": [
        "pallet1" : {
            "ID" : 123
            "batch": [
                123,
                321
            ]
            "date": "2012-04-21T18:25:43+05:00" // date of pallet preparation
            "canCount": 123 // number of can in the pallet
            "status": "in production" // "in storage" "Sent" 
            "decision": "none" // "ok" "not ok" "within limits"
            "decisionDate" : "2012-04-21T18:25:43+05:00"
            "samples" : [
                "sample1Id" : 1,
                "sample1Id" : 2
            ]
        }
        "pallet2" : {

        }
    ]
}

```

## Actual_Product

```json
Actual_Product {
    "Id" : 123
    Measurements [
        "Measurement1" : {
            "machineId" : 123
            "UOM" : "m" // unit of measure
            "lowerAcceptable" : 123
            "upperAcceptable" : 123
            "lowerInternal" : 123 // lower internal limit (still acceptable but a waring)
            "upperInternal" : 123 // upper internal limit (still acceptable but a waring)
            "samples" : [
                
            ]
        }
    ]
}

```