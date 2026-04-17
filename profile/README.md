# Windoors Automatic SRL

**Windoors Automatic** is a Romanian company focused on the **distribution, installation, and maintenance of automatic doors and entrance systems**.

Alongside the operational side of the business, we build and maintain a set of **private internal software projects** used for sales, service, operations, infrastructure, and systems integration.

## What Lives Here

This GitHub organization is the home for the internal tooling around the Windoors workflow stack:

- CRM and operational software
- backend APIs and business logic
- frontend applications for internal users
- deployment and server infrastructure
- small utility services for telephony and monitoring

## Current Repositories

| Repository | Description | Status |
|------------|-------------|--------|
| [`api`](https://github.com/windoors-automatic/api) | Django backend for the Windoors platform. Powers the REST API, admin, authentication flows, and the main business domains for service, sales, and management. | Active |
| [`windoorscrm-frontend`](https://github.com/windoors-automatic-srl/windoorscrm-frontend) | Next.js frontend for the internal CRM stack. Covers CRM overview, sales documents, management views, statistics, service products, revisions, interventions, and planning flows. | Active |
| [`infra`](https://github.com/windoors-automatic/infra) | Infrastructure and deployment repository for the Docker-based web platform behind `*.windoors.ro`, including reverse proxy, platform services, and deployment stacks. | Active |
| [`pbx-monitor`](https://github.com/windoors-automatic/pbx-monitor) | Lightweight monitoring service for the phone system. Listens to Asterisk AMI events and sends alerts when monitored PBX endpoints or contacts go offline. | Active |
| [`windoors-portal`](https://github.com/windoors-automatic-srl/windoors-portal) | Client-facing portal planned for service and maintenance workflows, including product visibility, intervention history, and support requests. | Planned |
| [`winmentor-classic-rest-adapter`](https://github.com/windoors-automatic-srl/winmentor-classic-rest-adapter) | Integration layer planned for exposing WinMentor Classic functionality through a modern REST API bridge. | Planned |

> Most repositories are private and are built specifically for internal company operations.

## Notes

- The older all-in-one `windoorscrm` setup has since been split into more focused repositories.
- The organization currently includes both production systems and supporting internal tooling.
- Planned projects stay listed here to reflect the intended direction of the platform.

## Maintained By

Internal development and maintenance are led by **Vlad Păun**, with the goal of keeping the tooling practical, maintainable, and easy to continue over time.

© 2026 Windoors Automatic SRL
