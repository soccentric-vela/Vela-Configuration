# Vela-Configuration

## Overview

Vela-Configuration is the on-device web configuration service (`webconfigd`): a C++ daemon and engine with a web frontend, serving HTTPS on port 8443. It is built and run as a Docker image, and packaged into the Vela OS layer.

## How it fits

![How Vela-Configuration fits in](docs/diagrams/system.drawio.svg)

meta-vela has recipes that fetch and build it into the device image. No other direct code connection was confirmed.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
