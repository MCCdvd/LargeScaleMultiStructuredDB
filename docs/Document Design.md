# Design

## Collection `pallets`

```json
{
  "_id": "PAL_1_123_0001",
  "orderNumber": 123,
  "customer": "Customer1",
  "date": "2026-12-08T10:18:00Z",
  "canCount": 12300,
  "status": "sent",
  "decision": "within_limits",
  "decisionDate": "2026-12-08T10:45:00Z",
  "batches": [
    {
      "number": 1042,
      "productLots": [
        {
          "standardProduct": "CAN_330ML_STD",
          "material": {
            "batch": "COIL_A_DR_01",
            "supplier": "COIL_A",
            "arrivalDate": "2026-12-01T08:30:00Z"
          },
          "unsampledProductIds": [
            "CAN_123_000043",
            "CAN_123_000044"
          ],
          "sampledProducts": [
            {
              "id": "CAN_123_000042",
              "samples": [
                {
                  "measurement": {
                    "machineId": "BM_01",
                    "UOM": "mm"
                  },
                  "date": "2026-12-08T10:15:02Z",
                  "value": 0.141,
                  "decision": "ok"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Collection `orders`

```json
{
  "_id": 123,
  "customer": "Customer1",
  "date": "2026-12-07T09:00:00Z",
  "quantity": 1722000,
  "expectedPallets": 140,
  "okProductsPallets": 138,
  "minimumPallets": 135,
  "status": "Sent",
  "sentPallets": 138,
  "sentWithinLimitsPallets": 138,
  "outInternalPallets": 4,
  "requests": [
    {
      "standardProduct": "CAN_330ML_STD",
      "quantity": 1722000
    }
  ]
}
```

## Collection `standard_products`

```json
{
  "_id": "CAN_330ML_STD",
  "description": "Standard 330ml aluminum beverage can",
  "measurements": [
    {
      "machineId": "BM_01",
      "UOM": "mm",
      "lowerAcceptable": 0.135,
      "upperAcceptable": 0.155,
      "lowerInternal": 0.138,
      "upperInternal": 0.152,
      "samplePercentage": 1
    }
  ]
}
```

## Collection `materials`

```json
{
  "_id": "COIL_A_DR_01",
  "supplier": "COIL_A",
  "arrivalDate": "2026-12-01T08:30:00Z"
}
```

## 5. Collection `supplier_sample_history`

```json
{
  "_id": {
    "supplier": "COIL_A",
    "date": "2026-12-08"
  },
  "totalSamples": 14200,
  "withinAcceptable": 13840,
  "outOfAcceptable": 360,
  "outOfInternal": 610
}
```