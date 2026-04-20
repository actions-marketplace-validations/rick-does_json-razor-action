# json-razor Action

GitHub Action that collapses repeated structures in JSON, YAML, and NDJSON files.

## Usage

### Basic usage (collapse to stdout)

```yaml
- uses: rick-does/json-razor-action@v1
  with:
    input: path/to/openapi.yaml
```

Output is captured in `steps.razor.outputs.result` if you need to use it in a subsequent step.

### Write to file

```yaml
- uses: rick-does/json-razor-action@v1
  with:
    input: path/to/big.json
    output: path/to/collapsed.json
```

### With options

```yaml
- uses: rick-does/json-razor-action@v1
  with:
    input: path/to/data.yaml
    output: path/to/collapsed.yaml
    format: yaml
    keep: 2
    depth: 3
    truncate: 50
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `input` | yes | — | Input file path |
| `output` | no | — | Output file path (optional; outputs to stdout if omitted) |
| `format` | no | auto | Force format: `json`, `yaml`, or `ndjson` |
| `keep` | no | 1 | Number of examples to keep per repeated structure |
| `depth` | no | unlimited | Stop collapsing below this nesting depth |
| `truncate` | no | 100 | Max string length before truncating |

## Outputs

| Output | Description |
|--------|-------------|
| `result` | Collapsed content as a string (only when `output` is not specified) |

## Example: Validate OpenAPI spec in CI

```yaml
name: validate-openapi

on:
  pull_request:
    paths:
      - openapi.yaml

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Collapse OpenAPI spec
        uses: rick-does/json-razor-action@v1
        with:
          input: openapi.yaml
          output: openapi-collapsed.yaml
      
      - name: Check for changes
        run: |
          if git diff --quiet openapi-collapsed.yaml; then
            echo "✓ OpenAPI structure unchanged"
          else
            echo "⚠ OpenAPI structure changed"
            git diff openapi-collapsed.yaml
          fi
```

## Why collapse OpenAPI specs?

OpenAPI specs are long and repetitive — the same response structures appear across dozens of endpoints. Collapsing makes it easy to spot structural changes in CI before the spec is published.

See [json-razor](https://github.com/rick-does/json-razor) for details.
