<div align="center">

<img src="./assets/unraid-banner.png" alt="Unraid Infrastructure — self-hosted services, virtualisation and storage" width="100%">

**A personal home server and infrastructure learning environment**

</div>

## Overview

This project documents my self-hosted Unraid server, which I use to explore practical IT infrastructure, container deployment, virtualisation, storage management and troubleshooting. The system combines media services, personal workloads and an IT/cybersecurity learning environment on a compact home server.

My focus is hands-on operation: building and maintaining the host, configuring applications, investigating issues and documenting what I learn.

**Status:** Personal lab in use — continuously evolving. This is a portfolio documentation repository, not a live management console.

## Hardware

| Component | Configuration |
| --- | --- |
| Chassis | Jonsbo N4 |
| Motherboard | ASRock B365M Pro4 |
| Processor | Intel Core i5-9600 |
| Memory | 32 GB DDR4 (current); 64 GB planned upgrade |
| NVMe storage | 1 TB NVMe SSD, as documented in the server project |
| Additional storage | HDD/SSD storage; capacity and allocation to be confirmed from the current host inventory |
| Host operating system | Unraid |

The exact disk layout, parity allocation and current software versions will be documented after a fresh inventory. The memory target is a planned upgrade, not installed capacity.

## Infrastructure overview

```mermaid
flowchart TD
    C[Local client devices] --> H[Unraid server]
    H --> D[Docker workloads]
    H --> V[Virtual machine workloads]
    H --> S[Storage and data management]
    D --> M[Media and service workflows]
    D --> R[Research and experimentation]
    V --> L[Linux and security learning lab]
```

This is a logical overview rather than the physical network topology. It intentionally excludes IP addresses, external access configuration, network routes and exact disk assignments.

## Container and application experience

The services below have been used or explored during the server project. Their presence here does not assert that every service is currently running or that all integrations are complete.

| Workload | Services / technologies | Experience |
| --- | --- | --- |
| Media serving | Plex | Self-hosted media service configuration |
| Media management | Sonarr, Radarr, Prowlarr, Overseerr, qBittorrent | Container setup and integration workflows; for lawful content |
| Scheduled media | ErsatzTV | Channel scheduling, programme rotation and visual overlays |
| Media collection tooling | Kometa | Configuration and integration troubleshooting; token-dependent setup not fully verified |
| Service dashboard | Homepage | Central navigation for self-hosted services |
| Strategy research | Freqtrade | Docker-based historical backtesting and diagnostic analysis |
| Virtualisation | Linux virtual machines | Guest operating systems and hands-on lab exercises |

## Storage and maintenance

The server combines NVMe and additional physical storage for personal data and workloads. The project covers the practical relationship between application configuration, persistent data and storage allocation.

Areas of work include:

- Managing container applications and their persistent configuration.
- Reviewing disk and volume allocation during changes to the server.
- Investigating service connectivity and data-access problems.
- Planning memory and storage upgrades.
- Documenting recovery and backup procedures as they are validated.

No storage redundancy level, backup retention, restore-test outcome or current disk health is claimed without fresh evidence.

## Troubleshooting case study: host connectivity

During the Freqtrade data-download work, the server experienced connectivity problems. An archived diagnostic capture showed the physical interface attached to the host bridge, along with Docker and virtualisation network interfaces. Earlier troubleshooting also recorded a failed IP-level connectivity test with a network-unreachable error.

The investigation focused on differentiating DNS problems from lower-level routing or interface problems, reviewing local interface states, bridge membership and route information rather than treating every failure as an application problem.

See [sanitised case notes](./docs/network-troubleshooting.md). The complete original log and private network identifiers are not distributed. The final root cause and recovery steps are not asserted from the available evidence.

## Skills demonstrated

| Area | Practical focus |
| --- | --- |
| Hardware | Compact server assembly, component selection and upgrade planning |
| Linux administration | Shell-based diagnostics and understanding host/interface state |
| Containers | Docker deployment, service configuration and integration troubleshooting |
| Virtualisation | Operation of Linux guest systems for learning and experimentation |
| Networking | Host bridge awareness, local connectivity and troubleshooting |
| Documentation | Technical workflow explanation, diagrams and issue recording |

The security lab will be documented separately in the Cybersecurity HomeLab portfolio. This repository focuses on the infrastructure layer.

## Development and documentation roadmap

- [x] Establish the Unraid home server.
- [x] Configure and explore container workloads.
- [x] Run Linux virtual machines for practical lab work.
- [x] Investigate host networking and application integration problems.
- [ ] Upgrade memory from 32 GB to 64 GB.
- [ ] Capture a current sanitised hardware, storage and container inventory.
- [ ] Add annotated screenshots of the actual host and service views.
- [ ] Document and verify storage protection, backup and restore procedures.
- [ ] Publish a separate interactive Unraid installation guide.

## Scope and privacy

The documentation reflects my personal project history and the configuration confirmed during portfolio preparation. The live host was not accessed, and current service health, disk health, uptime, resource use and restore capability have not been independently verified.

This public repository does not contain real IP or MAC addresses, hostnames, credentials, API keys, tokens, private Docker configuration, personal media files or raw system logs. Diagrams are illustrative, not live telemetry.

---

Personal IT infrastructure portfolio project by **Roland Csubak**.
