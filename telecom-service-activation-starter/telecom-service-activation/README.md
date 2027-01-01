# Telecom Service Activation System

A fictional system-analysis portfolio case study for managing home-internet activation from customer request to successful provisioning.

**Important:** This is an independent conceptual project. It is not a real Kazakhtelecom system, production implementation, or description of an actual operator's internal processes.

## Problem
Activation may involve customer support, coverage validation, tariff selection, equipment checks, installation scheduling, provisioning and notifications. Without a clear workflow, requests may be delayed, duplicated or difficult to track.

## Goal
Define a traceable workflow and requirements for requesting and activating home internet.

## Scope
Customer/request data; coverage and tariff checks; equipment availability; installation scheduling; technician result; provisioning; notifications; request history.

Out of scope: real network configuration, payment processing, real customer data, production integrations and a working application.

## Deliverables
- `requirements/requirements.md` — functional and non-functional requirements
- `requirements/business-rules.md` — business rules and status transitions
- `requirements/use-cases.md` — use-case specifications
- `requirements/acceptance-criteria.md` — Given/When/Then criteria
- `diagrams/` — editable Mermaid diagram sources
- `api/api-specification.md` — REST API proposal and examples
- `api/openapi.yaml` — OpenAPI 3.0 draft
- `integrations/integration-specification.md` — integration behaviour and error handling

## Main workflow
1. Operator registers/selects a customer and enters the service address.
2. System checks coverage and available tariffs.
3. Equipment availability is checked.
4. Installation is scheduled.
5. Technician records the installation result.
6. If installation succeeds, the system requests provisioning.
7. System records activation result and notifies the customer.

## Assumptions
All systems and data in this case study are illustrative. Business policies, fields, security and integration contracts must be confirmed with stakeholders in a real project.

## Tools
- Diagrams: https://mermaid.live/ and https://app.diagrams.net/
- OpenAPI: https://editor.swagger.io/
- API testing: https://www.postman.com/

## Portfolio note
Present this as an independent system-analysis case study, not as commercial telecom experience.
