English | [简体中文](./README-CN.md) | [Русский](./README-RU.md)

# BASE MQTT BROKER

> **A community-maintained fork of [EMQX](https://github.com/emqx/emqx) v5.8.9.**

## About this project

`BASE MQTT BROKER` is a fork of the open-source [EMQX](https://github.com/emqx/emqx) MQTT broker, taken at **version 5.8.9**.

**Why this fork exists.** EMQX is no longer open source: newer releases are no longer distributed under an open-source license. This repository continues from the last open-source codebase (5.8.9) so that a free, open MQTT broker stays available and maintained.

**What we do here:**

- Continue development of the EMQX 5.8.9 codebase, released under this fork's own 1.x versioning.
- Fix bugs and issues.
- Track, triage and patch security vulnerabilities.

**What this fork is not:**

- It is **not** affiliated with, endorsed by, or sponsored by EMQ Technologies Co., Ltd. or the EMQX project. "EMQX" is a trademark of its respective owner and is used here only to describe the origin of the code.
- It is **not** a drop-in tracking of upstream: we do not merge changes from upstream releases that are no longer open source.

Full credit goes to the EMQX authors and contributors whose work this project builds on. Original commit history and copyright notices are preserved.

## Features (inherited from EMQX 5.8.9)

- Scalable MQTT broker with a masterless distributed architecture and horizontal scalability.
- Supports MQTT 3.1, 3.1.1 and 5.0 over TCP, TLS/SSL, WebSocket and QUIC, plus HTTP APIs.
- Built-in SQL-based rules engine to extract, filter, enrich and transform IoT data in real time.
- Multiple authentication and authorization mechanisms.
- Ops-friendly: dashboard, REST API and observability tooling.

## Branches and versioning

Versioning of this fork restarts from **1.0.0**, independent of the EMQX version numbers (the code base itself originates from EMQX 5.8.9).

| Branch | Purpose |
| ------ | ------- |
| `master` | The latest code. |
| `vx.y.z` | Released code, one branch per version (for example `v1.0.0`). |
| `original` | The untouched EMQX 5.8.9 original code, kept as the reference baseline. |
| all other branches | Feature development branches. |

## Build from source

Requirements: Erlang/OTP 25 or 26 (see [.tool-versions](./.tool-versions)), plus the usual build toolchain (`make`, `git`, a C compiler, etc.).

```bash
git clone https://github.com/thebases/base-mqtt.git
cd base-mqtt
make
_build/emqx/rel/emqx/bin/emqx console
```

> Note: internal application names, release artifacts and configuration keys still use the `emqx` name, to stay compatible with the 5.8.9 codebase.

## Documentation

This fork has not diverged significantly from EMQX 5.8.x, so the upstream 5.8 documentation is still largely applicable: [docs.emqx.com/en/emqx/v5.8](https://docs.emqx.com/en/emqx/v5.8/). Behavior that differs in this fork will be documented in this repository.

## Contributing

Issues and pull requests are welcome. Please see the [contributing guide](./CONTRIBUTING.md).

## Security

To report a vulnerability, please see [SECURITY.md](./SECURITY.md). Do not open public issues for security problems.

## License

See [LICENSE](./LICENSE). Source code in this repository is variously licensed:

- Default: Apache License 2.0, see [APL.txt](./APL.txt). This applies to all source files except folders that carry a different license file.
- Some directories under `apps/` (inherited from EMQX Enterprise code) are under the Business Source License 1.1; check the license file in each sub-directory (for example `apps/emqx_bridge_kafka/BSL.txt`) before using or redistributing that code.
