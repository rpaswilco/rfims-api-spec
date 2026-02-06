# rfims-api-spec

Proposed RSP-to-rFIMS API specification for Canada's RPAS Traffic Management (RTM) framework.

## What is rFIMS?

**rFIMS** (RPAS Flight Information Management System) is the centralized drone traffic management platform envisioned by NAV CANADA as part of Canada's RTM framework. It serves as the integration point between RTM Service Providers (RSPs) and the national airspace system.

This repository contains the **community-proposed API specification** defining how RSPs would connect to rFIMS — covering flight plan submission, airspace queries, real-time position tracking, conflict detection, and more.

## Status

> **Draft v0.1 — Community Proposal**
>
> This specification is authored by [RPAS Wilco](https://rpaswilco.com) based on the NAV CANADA RTM Concept of Operations (ConOps) v1.1. It is **not** an official NAV CANADA publication. It is published as an open reference to support industry alignment and accelerate RSP development.

## What's in the spec

- **15 REST endpoints** across 5 groups: Flight Plans, Airspace, Registration Validation, Reporting, SFOC Support
- **4 streaming endpoints**: Position & Tracking (gRPC), Conflict & Alert (SSE), Network ID Forwarding (gRPC), Message Distribution (WebSocket)
- **6 core data models**: FlightPlan, Waypoint, Volume4D, AirspaceElement, PositionReport, ConflictAlert
- **3 authentication methods**: Mutual TLS, OAuth2 + JWT, X.509 RSP Identity

## Quick start

The specification is a single [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0) file:

```
openapi.yaml
```

You can view it with any OpenAPI-compatible tool:

- **Swagger Editor**: [editor.swagger.io](https://editor.swagger.io) — paste or import the YAML
- **Redocly**: `npx @redocly/cli preview-docs openapi.yaml`
- **VS Code**: Install the [OpenAPI Editor](https://marketplace.visualstudio.com/items?itemName=42Crunch.vscode-openapi) extension

## Related

- [rFIMS.ca](https://rfims.ca) — Interactive explainer site for Canada's RTM framework
- [rFIMS.ca/developers](https://rfims.ca/developers) — API specification explorer with tabbed UI
- [NAV CANADA RTM ConOps v1.1](https://www.navcanada.ca) — Source framework document

## Contributing

We welcome contributions from the Canadian drone industry. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on proposing changes.

## License

[MIT](LICENSE) — RPAS Wilco
