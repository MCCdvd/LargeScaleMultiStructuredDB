# Design

## Collection `users`

Customer document:

```json
{
  "_id": 10,
  "username": "acme_buyer",
  "passwordHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "passwordSalt": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
  "email": "orders@acme.com",
  "role": "CUSTOMER",
  "companyName": "Acme Beverages",
  "address": "Via Roma 10, Pisa"
}
```

Manager document:

```json
{
  "_id": 2,
  "username": "m.rossi",
  "passwordHash": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "passwordSalt": "f9e8d7c6b5a4938271605f4e3d2c1b0a",
  "email": "m.rossi@plant.com",
  "role": "MANAGER",
  "employeeId": 504,
  "department": "Quality Control"
}
```

## Collection `products`

```json
{
  "_id": 1,
  "name": "CAN_330ML_STD",
  "description": "Standard 330ml aluminum beverage can",
  "requiredMaterials": [
    "aluminum",
    "epoxy_lacquer"
  ],
  "sensorSpecs": [
    {
      "machineId": "BM_01",
      "machineType": "laser_micrometer",
      "measurementType": "metal_thickness",
      "stage": "pre_coating",
      "UOM": "mm",
      "lowerAcceptable": 0.135,
      "upperAcceptable": 0.155,
      "lowerInternal": 0.138,
      "upperInternal": 0.152,
      "measurementPercentage": 0.2
    },
    {
      "machineId": "COAT_02",
      "machineType": "lacquer_coating_sensor",
      "measurementType": "epoxy_lacquer_weight",
      "stage": "post_coating",
      "UOM": "mg/dm2",
      "lowerAcceptable": 3.0,
      "upperAcceptable": 4.0,
      "lowerInternal": 3.2,
      "upperInternal": 3.8,
      "measurementPercentage": 0.2
    }
  ]
}
```

## Collection `material_batches`

```json
{
  "_id": "COIL_A_DR_01",
  "type": "aluminum",
  "supplier": "COIL_A",
  "arrivalDate": "2026-12-01T08:30:00Z"
}
```

## Collection `orders`

```json
{
  "_id": 123,
  "customerId": 10,
  "companyName": "Acme Beverages",
  "productId": 1,
  "date": "2026-12-07T09:00:00Z",
  "quantity": 1722000,
  "status": "sent"
}
```

## Collection `pallets`

```json
{
  "_id": "PAL_1_123_0001",
  "orderNumber": 123,
  "customerId": 10,
  "productId": 1,
  "date": "2026-12-08T10:18:00Z",
  "canCount": 12300,
  "status": "sent",
  "decision": "within_limits",
  "decisionDate": "2026-12-08T10:45:00Z",
  "decidedBy": 504,
  "batches": [
    {
      "number": 1042,
      "startDate": "2026-12-08T09:50:00Z",
      "endDate": "2026-12-08T10:18:00Z",
      "status": "completed",
      "materialBatches": [
        {
          "batch": "COIL_A_DR_01",
          "type": "aluminum",
          "supplier": "COIL_A",
          "arrivalDate": "2026-12-01T08:30:00Z"
        },
        {
          "batch": "LACQ_B_09",
          "type": "epoxy_lacquer",
          "supplier": "LACQ_B",
          "arrivalDate": "2026-12-03T14:00:00Z"
        }
      ],
      "measurements": [
        {
          "machineId": "BM_01",
          "measurementType": "metal_thickness",
          "stage": "pre_coating",
          "UOM": "mm",
          "date": "2026-12-08T10:15:02Z",
          "value": 0.141,
          "outcome": "ok"
        },
        {
          "machineId": "COAT_02",
          "measurementType": "epoxy_lacquer_weight",
          "stage": "post_coating",
          "UOM": "mg/dm2",
          "date": "2026-12-08T10:16:40Z",
          "value": 3.42,
          "outcome": "ok"
        }
      ]
    }
  ]
}
```
