# Stevedore

Stevedore turns a Docker Compose file into Kubernetes manifests you can
read, review and commit. It writes a plain Kustomize base: one file per
object, predictable names and labels, and the same output every time for
the same input.

It is early. Today it converts services that set only `image:`, into
Deployments. Anything else in the file stops the conversion with an
error that says what to change, rather than being dropped or guessed at.

## What it does

Given [examples/web-redis/compose.yaml](examples/web-redis/compose.yaml):

```yaml
name: web-redis

services:
  web:
    image: nginx:1.27-alpine
  cache:
    image: redis:7.4-alpine
```

```
$ stevedore convert -f examples/web-redis/compose.yaml -o out
Wrote 3 files to out
```

`out/` is a Kustomize base:

```
out/
├── cache-deployment.yaml
├── kustomization.yaml
└── web-deployment.yaml
```

```yaml
# out/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- cache-deployment.yaml
- web-deployment.yaml
```

```yaml
# out/web-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/instance: web-redis
    app.kubernetes.io/managed-by: stevedore
    app.kubernetes.io/name: web
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/instance: web-redis
      app.kubernetes.io/name: web
  strategy: {}
  template:
    metadata:
      labels:
        app.kubernetes.io/instance: web-redis
        app.kubernetes.io/managed-by: stevedore
        app.kubernetes.io/name: web
    spec:
      containers:
      - image: nginx:1.27-alpine
        name: web
        resources: {}
status: {}
```

Apply it to a namespace of your choice:

```sh
kubectl create namespace web-redis
kubectl -n web-redis apply -k out
```

The base sets no namespace on purpose. That belongs in an overlay, or on
the command line as above.

## What it refuses

Stevedore checks the Compose file against an allowlist before converting
it. A key it can't convert is an error, because a silently dropped
`ports:` or `volumes:` is worse than no output at all. Every problem is
reported in one go, each with its fix:

```yaml
# bad.yaml
services:
  api:
    build: .
    ports: ["8080:80"]
```

```
$ stevedore convert -f bad.yaml
error: validate "bad.yaml": no top-level name; add name: <project> so output does not depend on the directory or environment
service "api" has build but no image; Stevedore does not build images, so build and push it in CI, then set image
service "api": key "ports" is not supported yet; remove it (supported: image)
```

What is accepted today:

| Where | Keys |
| --- | --- |
| Top level | `name` (required), `services` (at least one) |
| Each service | `image` (required) |
| Anywhere | `x-*` extension fields, which are ignored |

The allowlist grows as each Compose key gets a proper conversion and a
golden test.

### Why `name:` is required

Without `name:`, Compose takes the project name from the directory the
file sits in, and `COMPOSE_PROJECT_NAME` can override it. The project
name becomes the `app.kubernetes.io/instance` label, so either would make
the same file produce different manifests on different machines.
Stevedore requires `name:` and ignores `COMPOSE_PROJECT_NAME`.

## How it works

1. **Load.** The file is read by
   [compose-go](https://github.com/compose-spec/compose-go), the library
   Docker Compose itself uses, so interpolation, `.env` files and
   defaults resolve as `docker compose` would resolve them.
2. **Check.** The raw file, before Compose adds its own defaults, is
   checked against the allowlist above.
3. **Model.** Services become a small intermediate model, sorted by name,
   so the renderer never depends on Compose types.
4. **Render.** Each service becomes a Deployment, built from the
   Kubernetes API types, and `kustomization.yaml` lists them.

### Output layout and labels

The rules are in [ADR 0002](docs/adr/0002-output-layout-and-labels.md).
In short:

- one object per file, named `<service>-<kind>.yaml`;
- `kustomization.yaml` lists the files in sorted order and sets no
  namespace;
- object names are the Compose service names, with no prefixes or hashes;
- every object carries `app.kubernetes.io/name` (the service),
  `app.kubernetes.io/instance` (the Compose project) and
  `app.kubernetes.io/managed-by: stevedore`;
- selectors use only `name` and `instance`. A Deployment's selector can't
  be changed once it exists, so nothing that might change later goes in
  it.

Running Stevedore twice on the same file gives byte-identical output, so
the result diffs cleanly in a pull request.

## Usage

```
stevedore convert [-f compose.yaml] [-o out]
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `-f`, `--file` | `compose.yaml` | Compose file to convert |
| `-o`, `--output` | `out` | Directory to write the Kustomize base to |

The output directory is created if needed. Files Stevedore writes are
overwritten; other files in the directory are left alone.

`stevedore --version` prints the version, and `stevedore completion`
generates shell completion.

## Install

On macOS, with Homebrew:

```sh
brew install leeclarkuk/tap/stevedore
```

Or download `stevedore` for Linux, macOS or Windows (amd64 or arm64) from
the [releases page](https://github.com/leeclarkuk/Stevedore/releases),
with `checksums.txt`. The latest release is
[v0.1.0](https://github.com/leeclarkuk/Stevedore/releases/tag/v0.1.0).

Or build from source with Go 1.27.4 or later:

```sh
go install github.com/leeclarkuk/stevedore/cmd/stevedore@latest
```

Releases are made by pushing a tag: see
[docs/releasing.md](docs/releasing.md).

## Build and test

```sh
make build    # ./bin/stevedore
make test     # unit and golden tests
make golden   # regenerate testdata/golden from examples/
make lint     # golangci-lint
make e2e      # convert every example and apply it to a kind cluster
```

Each directory in [examples/](examples/) has a matching set of expected
manifests in [testdata/golden/](testdata/golden/). A change to the output
shows up as a diff there, and CI fails if the golden files are out of
date.

`make e2e` converts each example, applies it to its own namespace in a
[kind](https://kind.sigs.k8s.io/) cluster (`stevedore-e2e`, created if
missing) and waits for every Deployment to become available. CI runs the
same thing.

## Roadmap

Phase 1 is the converter: more of Compose, one key at a time, each with
its own Kubernetes mapping and golden test. Ports, environment, volumes,
health checks and the rest are not there yet.

Phase 2 adds stowage plans: policy that can change the output, such as
adding labels, but never selectors. A `stevedore explain` command is
planned to show which Compose key, policy rule or default produced each
part of the output.

## Design decisions

- [ADR 0001: Go and compose-go](docs/adr/0001-go-and-compose-go.md)
- [ADR 0002: Output layout and labels](docs/adr/0002-output-layout-and-labels.md)

## Licence

[Apache 2.0](LICENSE)
