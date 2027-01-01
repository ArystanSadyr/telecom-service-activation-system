# Requirements

## 1. Purpose
The Telecom Service Activation System (TSAS) manages home-internet activation requests, coordinating validation, tariff selection, installation, provisioning and customer notification.

## 2. Actors
| Actor/System | Responsibility |
|---|---|
| Customer | Provides service and contact details |
| Operator | Creates and manages requests |
| Technician | Performs installation and records its result |
| TSAS | Validates requests, manages statuses and coordinates integrations |
| CRM | Customer records |
| GIS/Coverage Service | Address coverage check |
| Tariff Catalogue | Available tariffs |
| Inventory Service | Equipment availability |
| Scheduling Service | Appointment slots and reservations |
| Provisioning System | Technical service activation |
| Notification Service | SMS/email updates |
| Billing System | Billing eligibility/account preparation, if required |

## 3. Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Allow an authorised operator to create a customer record with required contact details. | Must |
| FR-02 | Allow an operator to create an activation request for an existing customer. | Must |
| FR-03 | Validate the service address and request a coverage check. | Must |
| FR-04 | Retrieve tariffs available for the address and service type. | Must |
| FR-05 | Allow one available tariff to be selected for the request. | Must |
| FR-06 | Check availability of equipment required for installation. | Should |
| FR-07 | Allow an authorised operator to schedule an installation appointment. | Must |
| FR-08 | Allow a technician to record installation outcome. | Must |
| FR-09 | Request provisioning only after successful installation. | Must |
| FR-10 | Store current request status and status-change history. | Must |
| FR-11 | Notify the customer about important status changes. | Should |
| FR-12 | Allow authorised users to search and view requests. | Must |
| FR-13 | Prevent duplicate requests caused by repeated submission. | Must |
| FR-14 | Log integration failures with correlation information. | Must |

## 4. Non-functional requirements
| ID | Requirement |
|---|---|
| NFR-01 | Restrict customer and request data by user role. |
| NFR-02 | Transmit personal data over secure channels. |
| NFR-03 | Validate input and return clear validation errors. |
| NFR-04 | Audit every status change with timestamp and actor/system. |
| NFR-05 | Use configurable integration timeouts and controlled retries. |
| NFR-06 | Prevent duplicate request creation and duplicate activation operations. |
| NFR-07 | Do not expose credentials, stack traces or sensitive integration details in user-facing errors. |
| NFR-08 | Support search by request ID, customer ID and status. |

## 5. Request statuses
| Status | Meaning |
|---|---|
| DRAFT | Being entered; not submitted |
| SUBMITTED | Submitted for validation |
| REJECTED | Cannot proceed, for example due to no coverage |
| PENDING_EQUIPMENT | Required equipment unavailable |
| READY_FOR_SCHEDULING | Validation passed; appointment can be arranged |
| SCHEDULED | Appointment assigned |
| INSTALLATION_IN_PROGRESS | Technician started work |
| INSTALLATION_FAILED | Installation unsuccessful |
| INSTALLED | Successful installation confirmed |
| ACTIVATION_PENDING | Provisioning is processing |
| ACTIVE | Service activated successfully |
| ACTIVATION_FAILED | Provisioning failed |
| CANCELLED | Cancelled by an authorised user |

## 6. Out of scope
Physical network design/construction; real-time technician tracking; payment collection/refunds; customer mobile application; production integrations.

## 7. Stakeholder questions
1. Which customer fields and identity checks are mandatory?
2. Does coverage lookup use free-text address or a standard address ID?
3. How are tariffs determined?
4. Who can cancel a request, and at which statuses?
5. What installation time windows are supported?
6. What retry policy applies to provisioning?
7. Which notification channels are required?
8. What data-retention rules apply?
