# Acceptance Criteria

Written in Given / When / Then format.

## AC-01 — Coverage available
**Given** an operator selected an existing customer and entered a valid address  
**And** coverage is available  
**When** the request is submitted  
**Then** the system creates a request with a unique ID and continues validation.

## AC-02 — No coverage
**Given** the coverage service reports no coverage  
**When** the result is processed  
**Then** status becomes `REJECTED`, the reason is stored and scheduling is unavailable.

## AC-03 — Equipment unavailable
**Given** coverage is available and a tariff is selected  
**And** required equipment is unavailable  
**When** the request is submitted  
**Then** status becomes `PENDING_EQUIPMENT` and scheduling is blocked.

## AC-04 — Duplicate submission
**Given** a request was submitted with idempotency key `K-123`  
**When** the same submission is repeated with `K-123`  
**Then** the original request is returned and no second request is created.

## AC-05 — Schedule installation
**Given** status is `READY_FOR_SCHEDULING` and a slot is available  
**When** an authorised operator confirms the slot  
**Then** the appointment is saved and status becomes `SCHEDULED`.

## AC-06 — Failed installation
**Given** the technician records an unsuccessful installation  
**When** the result is submitted  
**Then** status becomes `INSTALLATION_FAILED` and no provisioning request is sent.

## AC-07 — Successful activation
**Given** installation succeeded and status is `INSTALLED`  
**When** provisioning confirms activation  
**Then** status becomes `ACTIVE`, activation timestamp is stored and a notification is queued.

## AC-08 — Provisioning failure
**Given** status is `ACTIVATION_PENDING`  
**When** provisioning returns a definitive failure  
**Then** status becomes `ACTIVATION_FAILED`, the error is logged and the customer is not told the service is active.

## AC-09 — Provisioning timeout
**Given** an activation request was sent  
**When** provisioning does not respond before timeout  
**Then** the timeout is logged and operation status is checked before retry; a duplicate activation is not blindly submitted.

## AC-10 — Audit
**Given** a request status changes  
**When** the change is committed  
**Then** previous status, new status, timestamp and responsible actor/system are recorded.

## AC-11 — Access control
**Given** a user lacks permission  
**When** the user attempts an operation  
**Then** the operation is rejected and the request is not modified.

## AC-12 — Notification failure
**Given** service activation succeeded  
**When** notification delivery fails  
**Then** status remains `ACTIVE`, notification is queued for retry and the failure is logged.
