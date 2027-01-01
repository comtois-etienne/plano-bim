# Plano

Plano is a local-first tool for creating and editing functional and technical building plans as CityJSON.

[Open Plano](https://plano-bim.pages.dev) (password required)

To request a trial, write to [comtois.etienne+plano@outlook.com](mailto:comtois.etienne%2Bplano@outlook.com).

![School hierarchy in the Plano Dashboard](images/11-school-hierarchy.png)

See the [use cases](usecase.md) for a tour of the features and a complete example. This repository contains the documentation of Plano, not its source code.

## Architecture

- The Nuxt dashboard runs the Python project core in a Pyodide web worker.
- Project data stays in the browser unless exported or shared through the optional MCP connection.
- A project can have many `Building`, optional `BuildingPart` wings, and `BuildingRoom` objects. Rooms belong to the `Project` by default and can instead be nested under another room.
- New projects start with the `Project`, `Building`, `BuildingStorey`, and `BuildingRoom` types, which have no attributes other than their `guid`.
- No database or backend service is required.
- An optional local MCP companion connects an open project to Claude Desktop; see [Work with Claude](usecase.md#7-work-with-claude).

## Support the project

[Support Plano](https://paypal.me/devcomet)
