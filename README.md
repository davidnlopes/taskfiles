# Taskfiles

Reusable [Task](https://taskfile.dev) tasks that you include in other repositories. Each vertical, such as Terraform, is one YAML file with a documented public API. That API is a set of variables you set and tasks you call.

## Requirements

- Task 3.47 or later.
- A root `Taskfile.yml` with `version: '3'`. Task rejects an include whose `version` differs from the root.

## Add the repository to a project

To add this repository as a Git submodule at `.taskfiles`, run:

```bash
git submodule add https://github.com/davidnlopes/taskfiles.git .taskfiles
```

Clone projects that use it with `git clone --recurse-submodules`. In CI, enable recursive submodule checkout.

To update to a newer version, run:

```bash
git submodule update --remote .taskfiles
```

## Use a vertical

Include the vertical in your `Taskfile.yml`, set the variables you need, and call the tasks:

```yaml
version: '3'

vars:
  TERRAFORM_DIR: '{{.TERRAFORM_DIR | default "terraform"}}'
  TERRAFORM_WORKSPACE: '{{.TERRAFORM_WORKSPACE | default "my-project-dev"}}'

env:
  AWS_PROFILE: my-profile

includes:
  tf: .taskfiles/terraform.yml
```

Then run:

```bash
task --list                                # lists tasks
task tf:plan TERRAFORM_VAR_FILES=configs/dev.tfvars
task tf:apply TERRAFORM_AUTO_APPROVE=true
```

You choose each namespace in `includes`. This README uses `tf` and `go`, `docker` for the Docker vertical, and a flattened include for the tools vertical.

### Conventions

These rules apply to every vertical:

- Public variables are uppercase and use the vertical's prefix, for example `TERRAFORM_DIR`. Lowercase variables are internal and can change without notice.
- Optional variables have a default. Required variables have none, because their values depend on your project. Tasks stop before they run anything if a required variable is missing, and before their own commands if it is empty.
- Boolean variables accept only `true` or `false`. Any other value stops the task with an error.
- Variables that hold many values are space-separated strings. To keep a space inside a value, quote it, for example `DOCKER_BUILD_ARGS='TITLE="two words" VERSION=1'`. YAML lists are not supported.
- Tasks that run commands also accept an `*_ARGS` or `*_FLAGS` variable. Use it to pass flags that the vertical does not expose.

### Set variable values

Write each value in your Taskfile as `'{{.NAME | default "value"}}'`, in root `vars` or in the `vars` of an include. The command line and the environment can then override it.

Values resolve in this order, highest first:

1. `vars` on a `task:` call
2. The command line
3. The environment
4. The value in your Taskfile
5. The default in this repository

A plain `NAME: value` behaves differently. In the `vars` of an include, it beats the command line and the environment. In root `vars`, it beats the environment. It also beats the command line for any include that uses the `taskfile:` key.

An empty value on the command line falls back to the value in your Taskfile when you use the `default` form.

### Use a vertical more than once

To run the same vertical against several modules, include it under several namespaces:

```yaml
includes:
  api:
    taskfile: .taskfiles/golang.yml
    vars:
      GO_DIR: services/api
  worker:
    taskfile: .taskfiles/golang.yml
    vars:
      GO_DIR: services/worker
```

### Set the default task

`task` with no name runs the `default` task in your Taskfile. If you have none, Task lists the tasks and exits with an error status. To choose what it runs, define that task:

```yaml
includes:
  tf: .taskfiles/terraform.yml

tasks:
  default:
    cmds:
      - task: tf:plan
```

### Extend a task

To run your own step before a shared task, or to give it a project name, define a task that calls it. Add a `desc` to list your task in `task --list`:

```yaml
tasks:
  deploy:
    desc: Deploy the infrastructure
    deps: [check-credentials]
    cmds:
      - task: tf:apply

  check-credentials:
    cmds:
      - aws sts get-caller-identity
```

## Terraform (`terraform.yml`)

`terraform.yml` runs Terraform against one root module. It requires Terraform 1.4 or later. To use OpenTofu, set `TERRAFORM_BIN=tofu`.

| Task | Description |
| --- | --- |
| `init` | Initialise the root module. |
| `workspace` | Select `TERRAFORM_WORKSPACE`, creating it if missing. |
| `fmt` | Rewrite Terraform files to canonical format. |
| `fmt-check` | Fail if any Terraform file is not in canonical format. Rewrites nothing. |
| `validate` | Run `init -backend=false -lockfile=readonly`, then `validate`. Needs no cloud sign-in. |
| `tflint` | Install the pinned TFLint and run `tflint --recursive` in `TERRAFORM_DIR`. |
| `lint` | Check formatting and validate the configuration. |
| `plan` | Show the changes Terraform would make. |
| `apply` | Apply changes. |
| `destroy` | Destroy all resources. |
| `lock` | Record provider checksums for `TERRAFORM_LOCK_PLATFORMS`. |
| `docs` | Install the pinned terraform-docs and generate `README.md` in `TERRAFORM_DIR` and in each module under its `modules` folder. |
| `docs-check` | Fail if any of those `README.md` files is stale or missing. Rewrites nothing. |

### Terraform variables

| Variable | Default | Description |
| --- | --- | --- |
| `TERRAFORM_BIN` | `terraform` | Terraform executable. |
| `TERRAFORM_ENV` | (empty) | Environment assignments that prefix every Terraform command, for example `AWS_PROFILE=my-profile`. |
| `TERRAFORM_DIR` | `.` | Root module directory, passed to `-chdir`. |
| `TERRAFORM_WORKSPACE` | (empty) | Workspace to select, created if missing. If empty, the tasks do not touch workspaces. |
| `TERRAFORM_VAR_FILES` | (empty) | Space-separated `.tfvars` files for `plan`, `apply`, and `destroy`. If empty, no `-var-file` flag is passed. |
| `TERRAFORM_AUTO_APPROVE` | `false` | If `true`, adds `-auto-approve` to `apply` and `destroy`. |
| `TERRAFORM_INIT_ARGS` | (empty) | Extra flags for `init`, for example `-backend-config=backend.hcl`. |
| `TERRAFORM_PLAN_ARGS` | (empty) | Extra flags for `plan`, for example `-lock=false`. |
| `TERRAFORM_APPLY_ARGS` | (empty) | Extra flags for `apply`. |
| `TERRAFORM_DESTROY_ARGS` | (empty) | Extra flags for `destroy`. |
| `TERRAFORM_TFLINT_ARGS` | (empty) | Extra flags for `tflint`, for example `--config=.tflint.hcl`. |
| `TERRAFORM_DOCS_ARGS` | (empty) | Extra flags for `docs` and `docs-check`, for example `--recursive-path=submodules`. |
| `TOOLS_DIR` | `<root>/bin` | Directory `tflint` and terraform-docs are installed into. It is the Tools vertical's variable, shared by every vertical that installs a tool. |
| `TERRAFORM_LOCK_PLATFORMS` | `linux_amd64 linux_arm64 darwin_amd64 darwin_arm64 windows_amd64` | Platforms that `lock` records in `.terraform.lock.hcl`. |

`validate` also passes `TERRAFORM_INIT_ARGS` to its `init`. `tflint` installs TFLint into `TOOLS_DIR` (see Tools) and runs from `TERRAFORM_DIR`. `fmt-check`, `validate`, and `tflint` each run one tool, so combine them in your own gate, for example `task tf:fmt-check tf:validate tf:tflint`.

`docs` and `docs-check` install terraform-docs into `TOOLS_DIR` and render markdown tables of requirements, providers, modules, resources, inputs and outputs into `README.md`, between the terraform-docs markers, leaving any text outside them untouched. A provider or module version bump therefore changes the README, and `docs` must run again. Run `docs-check` in your quality gate: it fails when a README no longer matches the code.

Terraform runs with `-chdir=$TERRAFORM_DIR`, so it resolves relative paths in `TERRAFORM_VAR_FILES` and `TERRAFORM_*_ARGS` against `TERRAFORM_DIR`.

To give Terraform an environment variable that your other tasks must not see, use `TERRAFORM_ENV`. A root `env` in your Taskfile reaches every task, and an `env` on a task that calls a Terraform task does not reach it. The value is shell text, so quote any value that contains a space, for example `NAME="two words"`.

The variables use the `TERRAFORM_` prefix, not `TF_`. Terraform reads `TF_*` environment variables itself. For example, `TF_WORKSPACE` overrides workspace selection.

### Generate the READMEs of Terraform roots

`docs` and `docs-check` document one root per call, the root named by `TERRAFORM_DIR`. Call them from your Taskfile. Do not define a task that wraps them, except the `gen-docs` and `gen-docs-check` aggregates below.

- **One root:** call `tf:docs` from your Taskfile, and `tf:docs-check` from your quality gate.
- **Several roots:** define a `gen-docs` task in your root Taskfile that calls `tf:docs` once per root, passing the root in `TERRAFORM_DIR`, and a `gen-docs-check` task that calls `tf:docs-check` once per root the same way:

```yaml
tasks:
  gen-docs:
    desc: Generate the README.md of every Terraform root
    cmds:
      - task: tf:docs
        vars:
          TERRAFORM_DIR: terraform/network
      - task: tf:docs
        vars:
          TERRAFORM_DIR: terraform/bootstrap

  gen-docs-check:
    desc: Fail if any Terraform root README is stale or missing
    cmds:
      - task: tf:docs-check
        vars:
          TERRAFORM_DIR: terraform/network
      - task: tf:docs-check
        vars:
          TERRAFORM_DIR: terraform/bootstrap
```

Each root has its own call, so every root is listed in the Taskfile, and none depends on recursion from a parent root.

## Go (`golang.yml`)

`golang.yml` formats, lints, tests, and builds one Go module. It needs only the Go toolchain.

| Task | Description |
| --- | --- |
| `fmt` | Rewrite Go files with `gofmt -s`. |
| `fmt-check` | Fail if `gofmt -s` would change any file. Rewrites nothing. |
| `vet` | Run `go vet ./...`. |
| `golangci` | Install the pinned golangci-lint and run `golangci-lint run ./...` in `GO_DIR`. |
| `tidy` | Add missing and remove unused module requirements. |
| `tidy-check` | Fail if `go mod tidy` would change `go.mod` or `go.sum`. Rewrites nothing. |
| `lint` | Check `gofmt -s` formatting and run `go vet`. |
| `test` | Run tests, writing `GO_COVER_PROFILE` when set. |
| `cover-html` | Run tests and render the coverage profile as HTML. |
| `build` | Build `GO_BUILD_PKG` into `GO_BUILD_OUTPUT`. |

### Go variables

| Variable | Default | Description |
| --- | --- | --- |
| `GO_BIN` | `go` | Go executable. `gofmt` comes from the same toolchain's `GOROOT`. |
| `GO_ENV` | (empty) | Environment assignments that prefix `go test` and `go build`, for example `COVERAGE_OUTPUT=out.json`. |
| `GO_DIR` | `.` | Module directory. Every command runs from here. |
| `GO_BUILD_PKG` | `.` | Package that `build` compiles, for example `./cmd/api`. |
| `GO_BUILD_OUTPUT` | `<root>/bin/` | Output path. If it ends with `/`, Go names the binary after the package. |
| `GO_BUILD_OS` | (empty) | `GOOS` for `build` only. If empty, Go builds for the host OS. |
| `GO_BUILD_ARCH` | (empty) | `GOARCH` for `build` only. If empty, Go builds for the host architecture. |
| `GO_BUILD_CGO_ENABLED` | (empty) | `CGO_ENABLED` for `build` only, `0` or `1`. If empty, Go uses the value from the environment. |
| `GO_BUILD_FLAGS` | (empty) | Extra flags for `go build`, for example `-trimpath -ldflags="-s -w"`. |
| `GO_GOLANGCI_FLAGS` | (empty) | Extra flags for `golangci-lint run`, for example `--timeout=5m`. |
| `GO_TEST_CMD` | `<GO_BIN> test` | Command that `test` runs, followed by `GO_TEST_FLAGS`, the coverage flag, and `GO_TEST_PKGS`. |
| `GO_TEST_PKGS` | `./...` | Packages that `test` runs. |
| `GO_TEST_FLAGS` | (empty) | Extra flags for `go test`, for example `-v -race -tags=integration`. |
| `GO_COVER_PROFILE` | `cover.out` | Coverage profile that `test` writes. If empty, `test` does not collect coverage. |
| `GO_COVER_HTML` | `cover.html` | HTML report that `cover-html` writes. |

`golangci` reads the project's own `.golangci.yml` from `GO_DIR` or a parent directory, so keep the linter set in the project. It runs one tool, so combine it with the other checks in your own gate, for example `task go:fmt-check go:tidy-check go:golangci`.

Commands run from `GO_DIR`, so Go resolves relative paths in `GO_BUILD_OUTPUT`, `GO_COVER_PROFILE`, and `GO_COVER_HTML` against `GO_DIR`.

`GO_BUILD_OS`, `GO_BUILD_ARCH`, and `GO_BUILD_CGO_ENABLED` apply only to `build`. If you export `GOOS` instead, `go test` and `go vet` also compile for that OS, and `go test` cannot run a binary built for another OS.

To give Go an environment variable that your other tasks must not see, use `GO_ENV`. The value is shell text, so quote any value that contains a space, for example `NAME="two words"`. `cover-html` forwards it to `test`.

To run tests through another runner, set `GO_TEST_CMD`. For example, [gotestsum](https://github.com/gotestyourself/gotestsum) prints each test as it finishes, while `go test` holds back a package's output until the whole package is done. End the command with `--`, so that gotestsum passes the flags and packages after it to `go test`:

```yaml
includes:
  go:
    taskfile: .taskfiles/golang.yml
    vars:
      GO_TEST_CMD: '{{.GO_TEST_CMD | default "go tool gotestsum --format testname --"}}'
```

To build a second binary, call `build` again with other values:

```yaml
tasks:
  build-seed:
    cmds:
      - task: go:build
        vars:
          GO_BUILD_PKG: ./cmd/seed
          GO_BUILD_OUTPUT: '{{.ROOT_DIR}}/bin/seed'
```

## Node (`node.yml`)

`node.yml` installs dependencies and runs the package scripts of one npm package. Every task runs a script from `package.json`, so `package.json` stays the source of truth for the commands. It supports npm only.

| Task | Description |
| --- | --- |
| `install` | Install locked dependencies with `npm ci`. |
| `fmt` | Run the `NODE_FMT_SCRIPT` package script. |
| `lint` | Run each `NODE_LINT_SCRIPTS` package script, in order. |
| `test` | Run the `NODE_TEST_SCRIPT` package script. |
| `build` | Run the `NODE_BUILD_SCRIPT` package script. |
| `audit` | Audit dependencies for known vulnerabilities. |

`install` runs once per `task` invocation and skips when `node_modules/.package-lock.json` is newer than `package-lock.json`. Other tasks do not call `install`. To install first, add a `deps` entry that calls `install` in your own task.

### Node variables

| Variable | Default | Description |
| --- | --- | --- |
| `NODE_BIN` | `npm` | Package manager executable. |
| `NODE_DIR` | `.` | Directory that holds `package.json`. Every command runs from here. |
| `NODE_INSTALL_FLAGS` | (empty) | Extra flags for `npm ci`, for example `--ignore-scripts`. |
| `NODE_FMT_SCRIPT` | `format` | Script that `fmt` runs. |
| `NODE_LINT_SCRIPTS` | `lint` | Space-separated scripts that `lint` runs in order. `lint` stops at the first failure. |
| `NODE_TEST_SCRIPT` | `test` | Script that `test` runs. |
| `NODE_BUILD_SCRIPT` | `build` | Script that `build` runs. |
| `NODE_AUDIT_FLAGS` | (empty) | Extra flags for `npm audit`, for example `--audit-level=high`. |

`lint` is check-only when your scripts are. Point `NODE_LINT_SCRIPTS` at scripts that do not rewrite files.

## Lint (`lint.yml`)

`lint.yml` lints the files that Git tracks in `LINT_DIR`, so ignored and untracked files never fail a check. Each task installs its pinned tool into `TOOLS_DIR` first and does nothing when the directory has no matching tracked file. The `ast-grep` tasks instead do nothing when `LINT_DIR` has no `sgconfig.yml`. It needs Git, `curl`, `tar`, and `unzip`. It needs no Python.

| Task | Description |
| --- | --- |
| `yaml` | Run `yamllint --strict` over tracked `*.yml` and `*.yaml` files. yamllint reads the `.yamllint` file in `LINT_DIR`. |
| `actions` | Run `actionlint` when `.github/workflows` holds tracked workflows. |
| `shell` | Run `shellcheck` over tracked `*.sh` files. |
| `ast-grep` | Run `ast-grep scan` with the project's `sgconfig.yml`, including hidden folders such as `.github`, but not `.git`. |
| `ast-grep-test` | Run `ast-grep test --skip-snapshot-tests` with the project's `sgconfig.yml`. |

### Lint variables

| Variable | Default | Description |
| --- | --- | --- |
| `LINT_DIR` | `.` | Directory of the Git repository to lint. Every command runs from here. |
| `LINT_YAML_FLAGS` | (empty) | Extra flags for `yamllint`, for example `-c .yamllint.yml`. |
| `LINT_ACTIONS_FLAGS` | (empty) | Extra flags for `actionlint`, for example `-ignore SC2086`. |
| `LINT_SHELL_FLAGS` | (empty) | Extra flags for `shellcheck`, for example `--severity=warning`. |
| `LINT_AST_GREP_FLAGS` | (empty) | Extra flags for `ast-grep scan`, for example `--globs '!vendor/**'` to skip a folder. |

## Docker (`docker.yml`)

`docker.yml` builds an image and pushes it to a registry as two separate tasks. It requires Docker 23.0 or later, where `docker build` uses BuildKit. Run `docker login` before you push.

| Task | Description |
| --- | --- |
| `build` | Build the image and tag it locally. |
| `push` | Push the tags that `build` created to `DOCKER_REGISTRY`. |

To test an image and then push the same image, run `build` and then `push`, with the same `DOCKER_REGISTRY`, `DOCKER_IMAGE`, and `DOCKER_TAGS`:

```yaml
vars:
  DOCKER_REGISTRY: '{{.DOCKER_REGISTRY | default "ghcr.io/my-org"}}'
  DOCKER_IMAGE: '{{.DOCKER_IMAGE | default "my-app"}}'

includes:
  docker: .taskfiles/docker.yml
```

```bash
task docker:build DOCKER_TAGS="1.2.0 latest"
task docker:push DOCKER_TAGS="1.2.0 latest"
```

To publish a multi-platform image, pass `--push` to `build`, because a local image store might not hold one. The builder must support every platform you list. To select a builder, pass `--builder` in `DOCKER_BUILD_FLAGS`:

```bash
task docker:build DOCKER_TAGS=1.2.0 DOCKER_BUILD_PLATFORMS="linux/amd64 linux/arm64" DOCKER_BUILD_FLAGS=--push
```

### Docker variables

| Variable | Default | Description |
| --- | --- | --- |
| `DOCKER_IMAGE` | Required | Image name without registry or tag, for example `my-app`. |
| `DOCKER_REGISTRY` | Required by `push`, and by `build` when `DOCKER_BUILD_FLAGS` contains `--push` | Registry and optional namespace, for example `ghcr.io/my-org`. If you set it for `build`, it prefixes the local tags. |
| `DOCKER_BIN` | `docker` | Docker executable. |
| `DOCKER_TAGS` | `latest` | Space-separated image tags. |
| `DOCKER_BUILD_CONTEXT` | `.` | Build context. |
| `DOCKER_BUILD_FILE` | (empty) | Dockerfile path, relative to the task's working directory. If empty, Docker uses `Dockerfile` in the build context. |
| `DOCKER_BUILD_TARGET` | (empty) | Build stage to stop at. If empty, Docker builds the last stage. |
| `DOCKER_BUILD_ARGS` | (empty) | Space-separated `KEY=VALUE` entries, passed as `--build-arg`. |
| `DOCKER_BUILD_PLATFORMS` | (empty) | Space-separated platforms, for example `linux/amd64 linux/arm64`. If empty, Docker builds for the host platform. |
| `DOCKER_BUILD_FLAGS` | (empty) | Extra flags for `docker build`, for example `--pull --no-cache`. |
| `DOCKER_PUSH_FLAGS` | (empty) | Extra flags for `docker push`, for example `--quiet`. |

The variables avoid names that the Docker CLI reads from the environment. For example, `DOCKER_CONTEXT` selects a Docker context, so the build context variable is `DOCKER_BUILD_CONTEXT`.

## Tools (`tools.yml`)

`tools.yml` installs pinned command-line tools into one project directory, so every machine and CI runner uses the same versions. Each tool has its own task. A task skips when the installed tool already reports the pinned version, and reinstalls when you change the version. The tasks need `curl`, `tar`, and `unzip`. `install-ansible-lint` is the only task that needs Python 3 with `venv`. It installs into the virtual environment `TOOLS_DIR/.venv`, with a link to the executable in `TOOLS_DIR`.

Include it with `flatten: true`, depend on the tools a task needs, and call them from `TOOLS_DIR`:

```yaml
includes:
  tools:
    taskfile: .taskfiles/tools.yml
    flatten: true

tasks:
  lint:
    deps: [install-tflint, install-actionlint]
    cmds:
      - '{{.ROOT_DIR}}/bin/tflint --recursive'
      - '{{.ROOT_DIR}}/bin/actionlint'
```

Call the tools by path. When `PATH` is already set in the environment, Task keeps that value and ignores a `PATH` in a Taskfile's `env`.

In an included Taskfile, refer to the tasks from the root namespace, for example `deps: [':install-kubectl']`.

| Task | Description |
| --- | --- |
| `install-ast-grep` | Install ast-grep `TOOLS_AST_GREP_VERSION`. |
| `install-helm` | Install Helm `TOOLS_HELM_VERSION`. |
| `install-kubectl` | Install kubectl `TOOLS_KUBECTL_VERSION`. |
| `install-flux` | Install the Flux CLI `TOOLS_FLUX_VERSION`. |
| `install-yq` | Install yq `TOOLS_YQ_VERSION`. |
| `install-terraform` | Install Terraform `TOOLS_TERRAFORM_VERSION`. |
| `install-packer` | Install Packer `TOOLS_PACKER_VERSION`. |
| `install-talosctl` | Install talosctl `TOOLS_TALOSCTL_VERSION`. |
| `install-kind` | Install kind `TOOLS_KIND_VERSION`. |
| `install-tflint` | Install TFLint `TOOLS_TFLINT_VERSION`. |
| `install-kubeconform` | Install kubeconform `TOOLS_KUBECONFORM_VERSION`. |
| `install-actionlint` | Install actionlint `TOOLS_ACTIONLINT_VERSION`. |
| `install-chainsaw` | Install Chainsaw `TOOLS_CHAINSAW_VERSION`. |
| `install-kyverno` | Install the Kyverno CLI `TOOLS_KYVERNO_VERSION`. |
| `install-yamllint` | Install yamllint `TOOLS_YAMLLINT_VERSION` as the standalone [go-yamllint](https://github.com/wasilibs/go-yamllint) binary. It needs no Python. |
| `install-shellcheck` | Install ShellCheck `TOOLS_SHELLCHECK_VERSION`. |
| `install-ansible-lint` | Install ansible-lint `TOOLS_ANSIBLE_LINT_VERSION`. |
| `install-golangci-lint` | Install golangci-lint `TOOLS_GOLANGCI_LINT_VERSION`. |
| `install-krr` | Install krr `TOOLS_KRR_VERSION`. krr publishes builds for Linux amd64 and macOS only. |

### Tools variables

| Variable | Default | Description |
| --- | --- | --- |
| `TOOLS_DIR` | `<root>/bin` | Directory the tools are installed into. |
| `TOOLS_AST_GREP_VERSION` | `0.51.4` | ast-grep version. |
| `TOOLS_HELM_VERSION` | `3.21.3` | Helm version, without the `v`. |
| `TOOLS_KUBECTL_VERSION` | `1.33.13` | kubectl version. |
| `TOOLS_FLUX_VERSION` | `2.9.4` | Flux CLI version. |
| `TOOLS_YQ_VERSION` | `4.53.6` | yq version. |
| `TOOLS_TERRAFORM_VERSION` | `1.15.9` | Terraform version. |
| `TOOLS_PACKER_VERSION` | `1.16.0` | Packer version. |
| `TOOLS_TALOSCTL_VERSION` | `1.13.9` | talosctl version. |
| `TOOLS_KIND_VERSION` | `0.33.0` | kind version. |
| `TOOLS_TFLINT_VERSION` | `0.66.0` | TFLint version. |
| `TOOLS_KUBECONFORM_VERSION` | `0.8.0` | kubeconform version. |
| `TOOLS_ACTIONLINT_VERSION` | `1.7.12` | actionlint version. |
| `TOOLS_CHAINSAW_VERSION` | `0.2.15` | Chainsaw version. |
| `TOOLS_KYVERNO_VERSION` | `1.20.0` | Kyverno CLI version. |
| `TOOLS_GOLANGCI_LINT_VERSION` | `2.15.0` | golangci-lint version. |
| `TOOLS_KRR_VERSION` | `1.31.3` | krr version. |
| `TOOLS_PYTHON_BIN` | `python3` | Python executable that creates the virtual environment for ansible-lint. |
| `TOOLS_YAMLLINT_VERSION` | `1.38.0` | yamllint version. |
| `TOOLS_SHELLCHECK_VERSION` | `0.12.0` | ShellCheck version. |
| `TOOLS_ANSIBLE_LINT_VERSION` | `26.11.1` | ansible-lint version. |

Set a version the same way as any other variable, for example `TOOLS_KUBECTL_VERSION: '{{.TOOLS_KUBECTL_VERSION | default "1.34.2"}}'` in the `vars` of the include.
