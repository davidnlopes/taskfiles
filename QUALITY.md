# Quality gates

Quality gates encode what a correct change on this project looks like. Run the deterministic gates locally before opening a pull request, and use your own judgment to assess the judgment gates (if they exist).

## Deterministic gates

| Name | Command | Purpose |
| --- | --- | --- |
| YAML | `task lint:yaml` | Every tracked YAML file passes yamllint in strict mode. |
| Workflows | `task lint:actions` | Every GitHub workflow passes actionlint. |
| Comments | `task lint:ast-grep` and `task lint:ast-grep-test` | No YAML file keeps a comment written for people, only comments a tool reads, and the rule's own tests pass. |
| Verticals load | `task check:verticals` | Every vertical parses and loads through the root Taskfile. |

## Changing the quality gates

* Never change this document without the user explicit approval.
* You can propose changes to this document (add, edit or remove gates), by showing the user the specific edits you want to make for his approval.
* When a deterministic gate changes, make sure `quality:gates` task on `Taskfile.yml` is updated accordingly.
