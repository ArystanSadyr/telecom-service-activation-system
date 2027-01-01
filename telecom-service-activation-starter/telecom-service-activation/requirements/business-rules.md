# Business Rules

| ID | Rule |
|---|---|
| BR-01 | An activation request must be linked to an existing customer. |
| BR-02 | Coverage must be confirmed before installation can be scheduled. |
| BR-03 | The selected tariff must be available for the requested address. |
| BR-04 | Installation can be scheduled only after validation passes and required equipment is available. |
| BR-05 | A request cannot become `ACTIVE` until installation succeeds and provisioning confirms activation. |
| BR-06 | Every request must have a unique request ID. |
| BR-07 | A negative coverage result sets status to `REJECTED`; the reason is stored. |
| BR-08 | Unavailable equipment sets status to `PENDING_EQUIPMENT`; scheduling is blocked until availability is confirmed. |
| BR-09 | Failed installation must not trigger provisioning; status becomes `INSTALLATION_FAILED`. |
| BR-10 | Repeated submission with the same idempotency key must not create another request. |
| BR-11 | An `ACTIVE` request cannot be activated again through the standard operation. |
| BR-12 | Status changes must follow the permitted lifecycle. |
| BR-13 | Only authorised operators manage requests; only authorised technicians submit installation results. |
| BR-14 | Cancellation must record actor, timestamp and reason. |

## Permitted status transitions
- `DRAFT` → `SUBMITTED` or `CANCELLED`
- `SUBMITTED` → `REJECTED`, `PENDING_EQUIPMENT` or `READY_FOR_SCHEDULING`
- `PENDING_EQUIPMENT` → `READY_FOR_SCHEDULING` or `CANCELLED`
- `READY_FOR_SCHEDULING` → `SCHEDULED` or `CANCELLED`
- `SCHEDULED` → `INSTALLATION_IN_PROGRESS` or `CANCELLED`
- `INSTALLATION_IN_PROGRESS` → `INSTALLATION_FAILED` or `INSTALLED`
- `INSTALLATION_FAILED` → `SCHEDULED` or `CANCELLED`
- `INSTALLED` → `ACTIVATION_PENDING`
- `ACTIVATION_PENDING` → `ACTIVE` or `ACTIVATION_FAILED`
- `ACTIVATION_FAILED` → `ACTIVATION_PENDING` or `CANCELLED`

Any unlisted transition is rejected unless an approved administrative correction process exists.

**Note:** These are proposed rules for a fictional case study. A real operator must confirm the lifecycle, cancellation rules and retry policy.
