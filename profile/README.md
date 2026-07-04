# trdlabs

Open-source infrastructure for algorithmic crypto trading.

## Repositories

<!-- markdownlint-disable MD013 -->

- [`sdk`](https://github.com/trdlabs/sdk) - TypeScript SDK for platform integration.
- [`backtester`](https://github.com/trdlabs/backtester) - Strategy backtesting.
- [`lab`](https://github.com/trdlabs/lab) - Agent workflows and research loops.
- [`office`](https://github.com/trdlabs/office) - Operator UI and workflows.
- [`mock-platform`](https://github.com/trdlabs/mock-platform) - Mock integration surface.

<!-- markdownlint-enable MD013 -->

## Architecture

The ecosystem is coordinated through a private control center repository:
`trdlabs/control-center`.

Public repositories expose stable SDKs, tools, examples, and validation surfaces.
Private platform/runtime details stay out of public repositories.

## Packages

- `@trdlabs/sdk` - planned public SDK package.

## Status

The ecosystem is under active development.
