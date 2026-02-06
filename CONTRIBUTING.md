# Contributing to rfims-api-spec

Thank you for your interest in contributing to the RSP-to-rFIMS API specification. This is a community-driven proposal, and input from the Canadian drone industry is essential to making it useful.

## How to propose changes

1. **Fork** this repository
2. **Create a branch** for your change (`git checkout -b proposal/add-telemetry-endpoint`)
3. **Make your changes** to `openapi.yaml` and update `CHANGELOG.md`
4. **Open a Pull Request** with a clear description of what you're proposing and why

## What kinds of contributions are welcome

- **New endpoints** — If the ConOps describes a capability not yet covered
- **Schema refinements** — Better field types, additional constraints, clearer descriptions
- **Example improvements** — More realistic request/response examples
- **Corrections** — If something contradicts the ConOps or Canadian regulations
- **Documentation** — Clearer descriptions, additional context, usage guides

## Guidelines

- Reference the NAV CANADA RTM ConOps v1.1 when proposing changes based on it
- Use speculative language ("proposed," "envisioned") — this is not an official specification
- Keep examples realistic and consistent with Canadian aviation context (Ottawa-area coordinates, Transport Canada references)
- Follow [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0) conventions

## Issues

Use [GitHub Issues](https://github.com/rpaswilco/rfims-api-spec/issues) to:

- Report errors or inconsistencies in the spec
- Suggest new endpoint groups or data models
- Ask questions about the specification
- Discuss architectural decisions

## Code of conduct

Be respectful and constructive. We're all working toward the same goal: a well-defined API that supports Canada's RTM framework.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
