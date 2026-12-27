# Getting started

## Prerequisites

- Docker, usable without sudo (`make docker-install` checks this)
- GNU Make

## Build

```sh
make build
make docker-build-arm64   # cross-build for arm64
```

## Run

```sh
make run        # https://localhost:8443, state in ./data
make run-mock   # fake sysroot, no hardware
make stop
```

## Test

```sh
make test
make test-sanitize
make lint
make check
```

## Troubleshooting

No known issues recorded.
