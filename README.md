<div align="center">

<img src="./assets/unraid-banner.png" alt="Unraid Infrastructure — self-hosted services, virtualisation and storage" width="100%">

**A self-hosted infrastructure and virtualisation lab**

</div>

## Overview

This project documents my self-hosted Unraid server, built to develop practical experience in IT infrastructure, container deployment, virtualisation, storage management and troubleshooting. It combines media services, local AI experimentation, personal workloads and a cybersecurity learning environment on a compact home server.

**Status:** In use and continuously evolving. This repository documents the infrastructure; it is not a live management console.

## Hardware

| Component | Current configuration |
| --- | --- |
| Chassis | Jonsbo N4 |
| Motherboard | ASRock B365M Pro4 |
| Processor | Intel Core i5-9600 @ 3.10 GHz |
| Graphics | MSI NVIDIA GeForce GTX 1650 — 4 GB GDDR6 |
| Memory | 32 GB DDR4 installed; 64 GB planned |
| Data array | 16 TB across four HDDs (6 + 3 + 4 + 3 TB) |
| Cache pool | 1 TB NVMe SSD · ZFS |
| Boot device | USB flash drive, approximately 64 GB |
| Operating system | Unraid |

Hardware inventory reflects the December 2026 screenshots and the project owner's component information. The array currently has **no parity disk**. The 64 GB memory target is a planned upgrade, not installed capacity.

## Logical infrastructure overview

```mermaid
flowchart TD
    C[Local client devices] --> H[Unraid host]
    H --> D[Docker workloads]
    H --> V[Virtual machines]
    H --> S[Storage]
    D --> M[Media and self-hosted services]
    D --> A[Local AI and automation]
    D --> B[Monitoring and backup tools]
    V --> L[Linux and security lab]
    V --> W[Windows and Android]
    S --> N[1 TB NVMe cache]
    S --> R[16 TB data array]
```

This is a logical overview, not a physical network map. Private network details are intentionally omitted.

## Container workloads

The server is organised into Docker application groups. The captured group view shows 39 grouped containers, with 36 running at the time of capture; additional standalone services are also visible. A running container does not by itself prove that the application or its integrations are fully functional.

| Workload | Selected tools | Practical focus |
| --- | --- | --- |
| Media and automation | Plex, ErsatzTV, Sonarr, Radarr, Prowlarr, Overseerr | Media service configuration, scheduling and integration |
| Local AI and voice | Ollama, Open WebUI, faster-whisper, Piper, LiveKit | Local model and voice-workflow experimentation |
| Networking and identity | Reverse proxy, DNS and Authentik | Service integration and identity-management exploration |
| Monitoring and utilities | Netdata, Glances, dashdot, Mosquitto | Resource visibility and application tooling |
| Data and backup | Immich, UrBackup, PostgreSQL, Redis | Persistent data, self-hosted photo management and backup tooling |
| Smart home | Home Assistant | Home automation experimentation |
| Research | Freqtrade | Containerised historical backtesting and diagnostics |

Services are shown as configured or explored, not as a guarantee of present availability. The detailed public installation guide is a separate project planned for publication.

## Virtualisation

Five virtual machines are configured on the host. These are used for operating-system experimentation and security learning.

| Guest | vCPUs | Allocated memory | Virtual disk |
| --- | ---: | ---: | ---: |
| Android | 2 | 3 GB | 15 GB |
| Kali Linux | 2 | 4 GB | 40 GB |
| Metasploitable | 2 | 1 GB | 8 GB |
| Ubuntu (defensive lab) | 2 | 4 GB | 30 GB |
| Windows 11 | 4 | 6 GB | 233 GB |

The VM inventory lists the GTX 1650 as the Windows 11 guest's graphics device. This documents the configuration, not a measured passthrough performance result. All guests were stopped when the screenshots were captured; they are started as needed. The cybersecurity exercises will be documented separately in the Cybersecurity HomeLab repository.

## Storage and maintenance

| Storage layer | Capacity | Filesystem / role |
| --- | ---: | --- |
| Data drive 1 | 6 TB | XFS |
| Data drive 2 | 3 TB | XFS |
| Data drive 3 | 4 TB | NTFS |
| Data drive 4 | 3 TB | NTFS |
| NVMe cache | 1 TB nominal | ZFS |
| USB boot | ~64 GB | Unraid boot media |

The host uses the array and cache for different workloads, including container application data, virtual machine disks and file shares. The December capture shows the array started and cache online, but no configured parity disk. Backup tooling is present; restore testing and retention policies are not yet documented. Parity and backup should be treated as separate protection measures.

## Screenshots

The images below document the host interface at the time of capture, not live telemetry.

### Host dashboard

![Unraid dashboard showing system resources, service groups and storage](./assets/screenshots/dashboard.webp)

### Docker workloads

![Privacy-redacted Docker workload overview](./assets/screenshots/docker-redacted.png)

### Virtual machines

![Virtual machine inventory and graphics assignment](./assets/screenshots/virtual-machines.webp)

<details>
<summary>Storage and file shares</summary>

![Privacy-redacted storage overview](./assets/screenshots/storage-redacted.png)

![Privacy-redacted file share allocation overview](./assets/screenshots/shares-redacted.png)

</details>

The dashboard and VM images are original captures; the Docker, storage and shares views are AI-assisted redacted derivatives for presentation. The redacted views are not exact forensic records; the written inventory above is based on the original captures. The generic host label remains visible in the original views.

## Troubleshooting case study: host connectivity

During Freqtrade data-download work, I investigated a server connectivity issue. Diagnostic captures showed the host bridge, Docker and virtualisation interfaces. An earlier IP-level test returned a network-unreachable error.

The investigation focused on differentiating DNS problems from lower-level routing or interface problems, reviewing link states, bridge membership and routing rather than assuming an application fault.

See [sanitised case notes](./docs/network-troubleshooting.md). Raw logs and private network identifiers are not distributed. The retained evidence does not establish the final root cause or exact recovery steps.

## Skills demonstrated

| Area | Practical focus |
| --- | --- |
| Hardware | Compact server assembly, component selection and upgrades |
| Linux administration | Shell diagnostics and host/interface state |
| Containers | Docker deployment, configuration and integration troubleshooting |
| Virtualisation | Guest provisioning, resource allocation and graphics-device assignment |
| Storage | Cache and data-array management, filesystem awareness |
| Monitoring | Service status and resource visibility |
| Networking | Bridge awareness, connectivity and troubleshooting |
| Documentation | Technical workflows, diagrams and issue recording |

## Roadmap

- [x] Establish the Unraid home server.
- [x] Configure container workloads and virtual machines.
- [x] Record current hardware and storage inventory.
- [x] Add GTX 1650 graphics hardware.
- [x] Investigate host networking and application integration problems.
- [ ] Expand memory from 32 GB to 64 GB.
- [ ] Review array parity and document backup and restore validation.
- [ ] Publish a separate interactive Unraid installation guide.
- [ ] Expand the separate Cybersecurity HomeLab documentation.

## Scope and privacy

The repository documents a personal infrastructure project using supplied screenshots and project information. It does not expose the live host, credentials, API keys, tokens, private network addresses, physical device serial numbers or personal files. Diagrams are illustrative. No independent health checks, uptime guarantees or recovery tests are claimed.

---

Personal IT infrastructure portfolio project by **Roland Csubak**.
