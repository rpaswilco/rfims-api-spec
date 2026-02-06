# Changelog

All notable changes to the RSP-to-rFIMS API specification will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1] - 2026-02-05

Initial draft of the RSP-to-rFIMS API specification.

### Added

- 5 REST endpoint groups: Flight Plans, Airspace, Registration Validation, Reporting, SFOC Support
- 4 streaming endpoints: Position & Tracking (gRPC), Conflict & Alert (SSE), Network ID Forwarding (gRPC), Message Distribution (WebSocket)
- 6 core data models: FlightPlan, Waypoint, Volume4D, AirspaceElement, PositionReport, ConflictAlert
- 3 authentication methods: Mutual TLS, OAuth2 + JWT, X.509 RSP Identity
- 10-step flight plan validation pipeline with PASS/WARNING/FAIL semantics
- Departure authorization workflow with time-bounded conditions
