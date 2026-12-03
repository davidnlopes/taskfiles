# Quality gates

## Deterministic gates

| Name | Command | Purpose |
| --- | --- | --- |
| YAML | `task lint:yaml` | Every tracked YAML file passes `yamllint --strict`. |
| Verticals load | `task check:verticals` | Every vertical parses and loads through the root Taskfile. |
