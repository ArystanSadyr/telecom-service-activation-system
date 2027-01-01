# Integration Specification

## 1. Purpose
This document describes conceptual integrations for TSAS. These are logical examples, not confirmed products, vendors or real operator interfaces.

## 2. Integration overview
| System | Purpose | Possible interaction |
|---|---|---|
| CRM | Customer information | REST API |
| GIS / Coverage Service | Address serviceability | REST API |
| Tariff Catalogue | Available plans/prices | REST API |
| Inventory Service | Equipment availability | REST API |
| Scheduling Service | Appointment slots/reservations | REST API |
| Billing System | Account/tariff eligibility | REST API or event |
| Provisioning System | Technical service activation | API or asynchronous event |
| Notification Service | SMS/email updates | Message queue or REST API |

## 3. Integration details

### CRM
**Purpose:** Verify customer and retrieve customer ID/contact details.  
**Input:** Customer ID or customer details.  
**Output:** Customer record or not-found/validation response.  
**Failure:** If CRM is unavailable, do not proceed using unverified customer information. Log the correlation ID and return a temporary error.

### GIS / Coverage Service
**Purpose:** Determine whether the address can receive the requested service.  
**Input:** Normalised address or address ID.  
**Output:** Coverage result, supported technology and optional coverage reference.  
**Failure:** Distinguish a business result (no coverage) from a technical failure (service unavailable).

### Tariff Catalogue
**Purpose:** Return tariffs available for the address and service type.  
**Input:** Address ID and service type.  
**Output:** Tariff IDs, names, speeds and prices.  
**Failure:** Do not use stale cached tariff data unless a cache policy is approved.

### Inventory Service
**Purpose:** Check required equipment availability.  
**Input:** Equipment type, quantity and service area.  
**Output:** Availability and optional reservation reference.  
**Failure:** If unavailable, set `PENDING_EQUIPMENT`. If the service is down, log the integration failure and retry according to policy.

### Scheduling Service
**Purpose:** Find and reserve an installation appointment.  
**Input:** Address, required skills/equipment and preferred time window.  
**Output:** Available slots or appointment confirmation.  
**Failure:** A slot conflict returns alternatives. After timeout, check whether reservation succeeded before attempting again.

### Billing System
**Purpose:** Validate account eligibility and prepare billing relationship for the selected tariff.  
**Input:** Customer ID, tariff ID and request ID.  
**Output:** Billing account reference or error.  
**Failure:** Whether billing approval blocks provisioning must be confirmed with stakeholders; this case study treats it as a possible dependency, not a fixed rule.

### Provisioning System
**Purpose:** Activate the technical service after successful installation.  
**Input:** Request ID, service/customer reference, tariff and installation reference.  
**Output:** Operation ID and activation result.  
**Failure:** Use an idempotency key or stable operation reference. After timeout, query operation status before retrying; timeout does not prove activation failed.

### Notification Service
**Purpose:** Send appointment and activation updates.  
**Input:** Customer contact, template and request/event reference.  
**Output:** Message ID and delivery status, if available.  
**Failure:** Notification failure must not reverse successful activation. Queue for retry and log the failure.

## 4. Common integration requirements
- Use HTTPS and service-to-service authentication.
- Apply connection and response timeouts.
- Include a correlation ID in requests and logs.
- Validate external responses before processing.
- Do not log passwords, tokens or unnecessary personal data.
- Map external errors to stable internal error codes.
- Retry only transient failures, with exponential backoff and a maximum retry count.
- Do not retry non-idempotent operations unless idempotency is guaranteed.
- Send persistent failures for operational investigation.
- Monitor response time, error rate and retry count.

## 5. Example error mapping
| External condition | Internal handling |
|---|---|
| Address not serviceable | Set `REJECTED` |
| Customer not found | Validation error; do not create request |
| External 5xx | Temporary integration failure; retry if safe |
| Timeout | Outcome may be unknown; query status before retry |
| Invalid response | Log integration error; do not process |
| Duplicate operation reference | Reconcile existing operation; do not create another |

## 6. Stakeholder questions
1. Which system is the source of truth for customer data?
2. Does coverage lookup use free-text address or standard address ID?
3. Which system owns tariff prices and eligibility?
4. When is equipment reserved?
5. Is billing approval required before provisioning?
6. Does provisioning support idempotency and operation-status lookup?
7. Which events trigger notifications?
8. What timeout/retry limits apply?
9. Which monitoring and alerting platform is used?
