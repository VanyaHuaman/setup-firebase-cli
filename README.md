# setup-firebase-cli

A GitHub Action that installs the Firebase CLI on your runner.

## Requirements

- **Node.js** and **npm** must be available on the runner prior to using this action
- Recommended: use `actions/setup-node` (or your internal mirror) before this action if Node is not pre-installed on your runner

## Usage

```yaml
steps:
  - uses: actions/setup-node@v4
    with:
      node-version: '20'

  - uses: your-org/setup-firebase-cli@v1
```

### With a specific version

```yaml
steps:
  - uses: your-org/setup-firebase-cli@v1
    with:
      version: '13.0.0'
```

## Inputs

| Input     | Required | Default  | Description                              |
|-----------|----------|----------|------------------------------------------|
| `version` | No       | `latest` | Firebase CLI version to install via npm  |

## Notes

- Installs `firebase-tools` globally via npm
- Installation is verified by running `firebase --version` after install
