## [Unreleased]

### Fixed

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

## [1.0.7](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.6...v1.0.7) (2026-04-07)


### Bug Fixes

* **ci:** deploy :latest tag, force revision via env var bump ([c03b9e7](https://github.com/wyre-technology/huntress-mcp/commit/c03b9e7eea0c48e1f39c92b63859cf4dc478b804))

## [1.0.6](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.5...v1.0.6) (2026-04-07)


### Bug Fixes

* list all tools upfront and allow unauthenticated tool discovery ([3a06154](https://github.com/wyre-technology/huntress-mcp/commit/3a06154a674cad78c908b47e044cda750b62cf4c))

## [1.0.5](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.4...v1.0.5) (2026-04-06)


### Bug Fixes

* switch from local file dependency to published @wyre-technology/node-huntress ([7aa08d5](https://github.com/wyre-technology/huntress-mcp/commit/7aa08d59be43b1be2340bea054ebe4de5fca22a0))

## [1.0.4](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.3...v1.0.4) (2026-04-06)


### Bug Fixes

* per-request MCP Server+Transport for gateway compatibility ([0211255](https://github.com/wyre-technology/huntress-mcp/commit/02112559035187a28f0839c5c508aef5befce5a1))

## [1.0.3](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.2...v1.0.3) (2026-04-06)


### Bug Fixes

* remove npm install -g npm@latest from Dockerfile ([c3ef8aa](https://github.com/wyre-technology/huntress-mcp/commit/c3ef8aafe501c8060640e1a0b7b94ad76b095246))

## [1.0.2](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.1...v1.0.2) (2026-02-26)


### Bug Fixes

* rename pack-mcpb to .cjs and handle npm ls exit code ([a47f294](https://github.com/wyre-technology/huntress-mcp/commit/a47f2943c53d90aff7f301d51aad579142536bac))

## [1.0.1](https://github.com/wyre-technology/huntress-mcp/compare/v1.0.0...v1.0.1) (2026-02-26)


### Bug Fixes

* bump release job to Node 22 (semantic-release requires >=20) ([3afe2d6](https://github.com/wyre-technology/huntress-mcp/commit/3afe2d664d3e15d5f8cceaaa6d770d4fe96e7bde))

# 1.0.0 (2026-02-26)


### Bug Fixes

* add missing semantic-release plugins and OSS files ([ebe6fd8](https://github.com/wyre-technology/huntress-mcp/commit/ebe6fd84c8703f5bf0fa42a79a9a1630b52a03d7))


### Features

* initial Huntress MCP server ([cd85aeb](https://github.com/wyre-technology/huntress-mcp/commit/cd85aeb5b64208fa7794f0e47d220fbfa033c586))
