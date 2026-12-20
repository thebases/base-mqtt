# Security Policy

`base-mqtt` is a community-maintained fork of [EMQX](https://github.com/emqx/emqx) 5.8.9. It is not affiliated with EMQ Technologies. Security issues in this repository are handled by this project's maintainers, not by the upstream EMQX team.

## Supported Versions

| Version                     | Supported             |
| --------------------------- | --------------------- |
| 1.x (latest release)        | :white_check_mark:    |
| Older 1.x releases          | :x:                   |
| Upstream EMQX (any version) | :x: (report upstream) |

Only the latest 1.x release of this fork receives security fixes (see the `v-x.y.z` release branches and `master` in the [README](./README.md#branches-and-versioning)). Upstream EMQX versions are not supported here; if a vulnerability affects only upstream code that this fork does not contain, please report it to the upstream project.

## Reporting a Vulnerability

**Please do not open a public issue for security problems.**

Report privately through GitHub's private vulnerability reporting:

<https://github.com/thebases/base-mqtt/security/advisories/new>

Please include:

1. A description of the vulnerability and its impact.
2. The affected version or commit.
3. Steps to reproduce, written in plain text (not only video or images), with a proof of concept if possible.
4. Any suggested fix or mitigation.

What to expect:

- We will acknowledge the report on a best-effort basis; this is a volunteer-maintained project and there is no guaranteed response time.
- We will confirm the issue, work on a fix, and coordinate disclosure with you. Please give us reasonable time to release a fix before publishing details.
- Reporters are credited in the advisory unless they prefer to stay anonymous.
- There is **no bug bounty program**.

## Qualifying Vulnerabilities

Any design or implementation issue that substantially affects the confidentiality, integrity or availability of the broker or its users' data is likely in scope. Common examples:

* Authentication or authorization flaws
* Remote code execution
* Cross-site scripting or cross-site request forgery in the dashboard
* Protocol-level flaws that allow bypassing ACLs or crashing the broker
* Vulnerable dependencies with a demonstrable impact on this project

## Non-qualifying Reports

These are typically not treated as vulnerabilities (we review case by case):

* Bugs requiring exceedingly unlikely user interaction
* Brute forcing and user enumeration
* Non-security bugs (please open a normal issue)
* Volumetric denial-of-service from simple traffic flooding

## Rules for Researchers

* Only test against your own deployments and accounts. Never access other people's data or disrupt other users.
* Do not run tools that generate very large volumes of traffic against systems you do not own.
* If the same vulnerability affects several components, combine them into one report.
