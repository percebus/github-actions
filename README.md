# github-actions

[`LICENSE`](./LICENSE.md) | [`TODO`s](./TODO.md)

- Pull Request
  - [![Pull Request](https://github.com/percebus/github-actions/actions/workflows/pull_request.yml/badge.svg?event=pull_request)](https://github.com/percebus/github-actions/actions/workflows/pull_request.yml)
- any
  - [![prettier-check](https://github.com/percebus/github-actions/actions/workflows/prettier-check.yml/badge.svg)](https://github.com/percebus/github-actions/actions/workflows/prettier-check.yml)
  - [![GitHub actions & workflows](https://github.com/percebus/github-actions/actions/workflows/github.yml/badge.svg)](https://github.com/percebus/github-actions/actions/workflows/github.yml)

GitHub re-usable Actions &amp; Workflows

## Repositories

### Compliance

| Name                                                                                 | CodeQL | `dependency-review` | `semantic-release` | comments                            |
| ------------------------------------------------------------------------------------ | ------ | ------------------- | ------------------ | ----------------------------------- |
| [`github-actions-compliance`](https://github.com/percebus/github-actions-compliance) | ✅\*   | ✅                  | ❌                 | `dependency-review`, `codeql`, etc. |

### Commons

| Name                                                                         | CodeQL | `dependency-review` | `semantic-release` | comments                        |
| ---------------------------------------------------------------------------- | ------ | ------------------- | ------------------ | ------------------------------- |
| [`github-actions-common`](https://github.com/percebus/github-actions-common) | ✅\*   | N/A                 | ❌                 | `checkout`, `ssh`, etc.         |
| [`commons`](https://github.com/percebus/commons)                             | ✅\*   | N/A                 | ❌                 | `scripts/`, `references/`, etc. |

### .NET

| Name                                                          | CodeQL | `dependency-review` | `semantic-release` |
| ------------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [`dotnet`](https://github.com/percebus/github-actions-dotnet) | ✅     | ❔                  | ❌                 |

### Node.js

| Name                                                      | CodeQL | `dependency-review` | `semantic-release` |
| --------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [`node`](https://github.com/percebus/github-actions-node) | ✅\*   | N/A                 | ❌                 |
| [`npm`](https://github.com/percebus/github-actions-npm)   | ✅\*   | ✅                  | ❌                 |
| [`nvm`](https://github.com/percebus/github-actions-nvm)   | ✅\*   | N/A                 | ❌                 |
| [`yarn`](https://github.com/percebus/github-actions-yarn) | ✅\*   | ✅                  | ❌                 |

#### lint

| Name                                                              | CodeQL | `dependency-review` | `semantic-release` |
| ----------------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [`prettier`](https://github.com/percebus/github-actions-prettier) | ✅\*   | N/A                 | ❌                 |

### Python

| Name                                                          | CodeQL | `dependency-review` | `semantic-release` |
| ------------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [`python`](https://github.com/percebus/github-actions-python) | ✅     | N/A                 | ❌                 |
| [`pip`](https://github.com/percebus/github-actions-pip)       | ✅     | ❔                  | ❌                 |
| [`pipx`](https://github.com/percebus/github-actions-pipx)     | ✅\*   | ✅                  | ❌                 |
| [`poetry`](https://github.com/percebus/github-actions-poetry) | ⚠️     | N/A                 | ❌                 |
| [`uv`](https://github.com/percebus/github-actions-uv)         | ✅\*   | N/A                 | ❌                 |

### Testing

| Name                                                          | CodeQL | `semantic-release` |
| ------------------------------------------------------------- | ------ | ------------------ |
| [testing](https://github.com/percebus/github-actions-testing) | ✅\*   | ❌                 |

### Containerization

| Name                                                                            | CodeQL | `dependency-review` | `semantic-release` |
| ------------------------------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [containerization](https://github.com/percebus/github-actions-containerization) | ✅\*   | ❔                  | ❌                 |
| [`docker`](https://github.com/percebus/github-actions-docker)                   | ✅\*   | ❔                  | ❌                 |

#### Orchestration

| Name                                                      | CodeQL | `dependency-review` | `semantic-release` |
| --------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [`helm`](https://github.com/percebus/github-actions-helm) | ✅\*   | ❔                  | ❌                 |

### Infrastructure as Code

| Name                                                                | CodeQL | `dependency-review` | `semantic-release` |
| ------------------------------------------------------------------- | ------ | ------------------- | ------------------ |
| [`terraform`](https://github.com/percebus/github-actions-terraform) | ✅\*   | ❔                  | ❌                 |
| [`tflint`](https://github.com/percebus/github-actions-tflint)       | ✅\*   | ❔                  | ❌                 |
