# Use Cases

## UC-01 — Register customer
**Primary actor:** Operator  
**Preconditions:** Operator is authenticated and authorised.  
**Trigger:** Customer requests service and cannot be found.

**Main flow**
1. Operator opens customer registration.
2. Operator enters required details and contact information.
3. System validates fields.
4. System searches for possible duplicates.
5. System creates the customer record.
6. System returns the customer ID.

**Alternatives**
- Invalid/missing fields: show validation errors; do not create record.
- Possible duplicate: show matching record and request confirmation.

**Postcondition:** Customer record exists, or no record is created.

## UC-02 — Submit activation request
**Primary actor:** Operator  
**Supporting systems:** CRM, Coverage Service, Tariff Catalogue, Inventory Service  
**Preconditions:** Customer exists; operator is authenticated.  
**Trigger:** Customer requests home internet.

**Main flow**
1. Operator selects the customer and enters the service address.
2. System validates the address.
3. System requests a coverage check.
4. Coverage Service confirms availability.
5. System retrieves available tariffs.
6. Operator selects a tariff.
7. System checks required equipment.
8. System creates a request with a unique ID.
9. System sets status to `READY_FOR_SCHEDULING` if all checks pass.
10. System displays request ID and status.

**Alternatives**
- Invalid address: request correction.
- No coverage: set `REJECTED`, save reason.
- Coverage service unavailable: log integration failure and return temporary error.
- Equipment unavailable: set `PENDING_EQUIPMENT`.
- Repeated submission: return existing request for the idempotency key.

**Postcondition:** Request exists with an appropriate status, or creation is rejected with a reason.

## UC-03 — Schedule installation
**Primary actor:** Operator  
**Supporting system:** Scheduling Service  
**Precondition:** Request status is `READY_FOR_SCHEDULING`.  
**Trigger:** Operator starts scheduling.

**Main flow**
1. Operator opens the request.
2. System displays available appointment slots.
3. Operator selects a slot.
4. System checks availability.
5. System reserves the slot and assigns a technician/team.
6. System sets status to `SCHEDULED`.
7. System queues appointment confirmation for the customer.

**Alternatives**
- Slot unavailable: display other slots.
- Scheduling service unavailable: log failure; keep request `READY_FOR_SCHEDULING`.
- Cancellation: authorised operator cancels and records reason.

**Postcondition:** Appointment is scheduled, or request remains ready for scheduling.

## UC-04 — Record installation and activate service
**Primary actor:** Technician  
**Supporting systems:** Provisioning System, Notification Service  
**Precondition:** Request is `SCHEDULED` or `INSTALLATION_IN_PROGRESS`.  
**Trigger:** Technician completes the visit.

**Main flow**
1. Technician opens assigned request.
2. Technician starts work; status becomes `INSTALLATION_IN_PROGRESS`.
3. Technician records successful installation.
4. System sets status to `INSTALLED`.
5. System sets status to `ACTIVATION_PENDING`.
6. System sends activation request to Provisioning System.
7. Provisioning confirms activation.
8. System sets status to `ACTIVE` and stores activation timestamp.
9. System sends activation confirmation to customer.

**Alternatives**
- Installation fails: set `INSTALLATION_FAILED`; do not call provisioning.
- Provisioning returns failure: set `ACTIVATION_FAILED`, log error and allow controlled retry/investigation.
- Provisioning times out: check operation status before retrying; timeout does not prove failure.
- Notification fails: keep request `ACTIVE`; queue notification retry and log failure.

**Postcondition:** Service is active, or failure is recorded with a reason.

## UC-05 — View request
**Primary actor:** Operator  
**Precondition:** Operator is authenticated and authorised.  
**Main flow**
1. Operator searches by request ID, customer ID or status.
2. System displays matching requests.
3. Operator opens a request.
4. System displays details, status, appointment and status history.

**Alternatives:** No matches produces an empty-result message; unauthorised access is rejected and logged.  
**Postcondition:** No data is changed.
