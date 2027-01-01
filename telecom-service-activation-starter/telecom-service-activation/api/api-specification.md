# API Specification

## 1. General
Proposed REST API for this fictional case study.
- Base URL: `https://api.example.com/v1` (placeholder, not real)
- Format: JSON
- Transport: HTTPS
- Authentication: Bearer token (assumption)
- Timestamps: ISO 8601 UTC

## 2. Endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/customers` | Create customer |
| GET | `/customers/{customerId}` | Get customer |
| GET | `/coverage?address={address}` | Check coverage |
| GET | `/tariffs?addressId={addressId}` | List available tariffs |
| POST | `/activation-requests` | Create request |
| GET | `/activation-requests/{requestId}` | Get request/status |
| POST | `/activation-requests/{requestId}/appointments` | Schedule installation |
| PATCH | `/activation-requests/{requestId}/installation-result` | Record installation result |
| POST | `/activation-requests/{requestId}/activation` | Start provisioning |
| GET | `/activation-requests/{requestId}/history` | Get status history |

## 3. Create customer
`POST /customers`
```json
{
  "firstName": "Ayan",
  "lastName": "Example",
  "phone": "+77000000000",
  "email": "ayan@example.com"
}
```
`201 Created`
```json
{
  "customerId": "CUS-1024",
  "firstName": "Ayan",
  "lastName": "Example",
  "phone": "+77000000000",
  "email": "ayan@example.com"
}
```

## 4. Check coverage
`GET /coverage?address=Almaty%2C%20Example%20Street%2015`
```json
{
  "address": "Almaty, Example Street 15",
  "coverageAvailable": true,
  "technology": "FIBER",
  "checkedAt": "2027-01-01T10:00:00Z"
}
```

## 5. List tariffs
`GET /tariffs?addressId=ADDR-500`
```json
{
  "items": [
    {
      "tariffId": "TAR-3",
      "name": "Home Internet 100",
      "downloadSpeedMbps": 100,
      "uploadSpeedMbps": 50,
      "monthlyPrice": 5990,
      "currency": "KZT"
    }
  ]
}
```
Tariff and price are fictional examples.

## 6. Create activation request
`POST /activation-requests`  
Header: `Idempotency-Key: <unique-value>`
```json
{
  "customerId": "CUS-1024",
  "address": {
    "city": "Almaty",
    "street": "Example Street",
    "building": "15",
    "apartment": "24"
  },
  "tariffId": "TAR-3"
}
```
`201 Created`
```json
{
  "requestId": "ACT-5001",
  "customerId": "CUS-1024",
  "tariffId": "TAR-3",
  "status": "READY_FOR_SCHEDULING",
  "createdAt": "2027-01-01T10:05:00Z"
}
```
A repeated request with the same idempotency key returns the existing request rather than creating a duplicate. The exact replay response code should be agreed.

## 7. Schedule installation
`POST /activation-requests/ACT-5001/appointments`
```json
{
  "slotId": "SLOT-2027-01-05-AM",
  "customerContactPhone": "+77000000000"
}
```
`201 Created`
```json
{
  "appointmentId": "APT-7001",
  "requestId": "ACT-5001",
  "scheduledStart": "2027-01-05T09:00:00Z",
  "scheduledEnd": "2027-01-05T12:00:00Z",
  "status": "SCHEDULED"
}
```

## 8. Record installation result
`PATCH /activation-requests/ACT-5001/installation-result`
```json
{
  "result": "SUCCESS",
  "completedAt": "2027-01-05T10:30:00Z",
  "comment": "Installation completed successfully."
}
```
Allowed result values: `SUCCESS`, `FAILED`.

## 9. Request activation
`POST /activation-requests/ACT-5001/activation`
`202 Accepted`
```json
{
  "requestId": "ACT-5001",
  "status": "ACTIVATION_PENDING",
  "operationId": "PROV-9001"
}
```
Activation may complete asynchronously. The client checks the request resource for the final status.

## 10. Error handling
| HTTP | Meaning | Example |
|---|---|---|
| 400 | Invalid input | Missing field |
| 401 | Unauthenticated | Missing/invalid token |
| 403 | Forbidden | Insufficient permission |
| 404 | Not found | Unknown request |
| 409 | Conflict | Invalid status transition or slot unavailable |
| 422 | Business validation failed | No coverage |
| 429 | Rate limited | Too many requests |
| 500 | Internal error | Unexpected failure |
| 502 | Upstream error | Invalid response from integration |
| 503 | Service unavailable | External service unavailable |
| 504 | Upstream timeout | Integration timed out |

Example:
```json
{
  "code": "COVERAGE_NOT_AVAILABLE",
  "message": "The selected address is not currently serviceable.",
  "correlationId": "corr-7f81a2"
}
```
Never expose stack traces, tokens or secrets in API errors.
