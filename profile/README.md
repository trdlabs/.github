# trdlabs

Open-source infrastructure for AI-assisted algorithmic crypto trading.

`trdlabs` is organized around small repositories with explicit boundaries:
public integration surfaces stay public, while private runtime and operations
details stay behind the control center.

## Repositories

<!-- markdownlint-disable MD013 -->

| Repository | Purpose | Status |
| --- | --- | --- |
| [`sdk`](https://github.com/trdlabs/sdk) | TypeScript SDK and consumer-facing contracts. | Public |
| [`backtester`](https://github.com/trdlabs/backtester) | Strategy backtesting, validation, and evidence flows. | Public |
| [`mock-platform`](https://github.com/trdlabs/mock-platform) | Mock platform for contract and integration testing. | Public |
| [`office`](https://github.com/trdlabs/office) | Operator UI and office workflows. | Public |
| [`control-center`](https://github.com/trdlabs/control-center) | Cross-repo coordination, operations, rollout notes, and agent context. | Private |
| [`.github`](https://github.com/trdlabs/.github) | Organization profile and shared GitHub templates. | Public |

<!-- markdownlint-enable MD013 -->

## Architecture Principles

- SDK contracts are the public integration boundary.
- Mock platform behavior validates contracts; it does not define production
  execution semantics.
- Control-center documentation coordinates cross-repo changes, deployments,
  observability, and operational memory.

## Packages

- [`@trdlabs/sdk`](https://www.npmjs.com/package/@trdlabs/sdk) - public
  TypeScript SDK package.

## Public And Private Boundaries

Public repositories are intended for SDKs, examples, tests, tooling, and
integration surfaces. Private repositories may contain platform runtime code,
deployment topology, access notes, and operational runbooks.

## Status

The ecosystem is under active development. Repository names, package names, and
public APIs may change before stable releases.
