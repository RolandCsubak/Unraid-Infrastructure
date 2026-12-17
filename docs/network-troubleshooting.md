# Case study: investigating server connectivity

## Context

During historical market-data retrieval experiments in the containerised Freqtrade environment, network access failed. Earlier troubleshooting recorded a network-unreachable error during an IP-level connectivity test. A later archived command-output capture included interface and route diagnostics from the Unraid host.

## Observations from the archived capture

| Observation | Meaning for investigation |
| --- | --- |
| Physical network interface reported UP and LOWER_UP | Link state was present at the time of that capture; this alone did not establish external connectivity. |
| Physical interface belonged to the primary network bridge | Host network configuration needed to be considered at the bridge level. |
| Multiple Docker bridges and a virtualisation bridge were present | Container and guest network paths needed to be distinguished from host connectivity. |
| An earlier IP-level connectivity test returned a network-unreachable error | DNS resolution alone could not explain that earlier symptom. |

These captures may refer to different points in troubleshooting. They are not a complete time-aligned incident log.

## Diagnostic approach

The captured troubleshooting included inspection of interface addresses, interface state, bridge relationships and routing information. Reviewing these layers helped narrow the investigation beyond the failing application.

## Scope of evidence

The final root cause, exact corrective action and recovery validation are not established by the retained excerpt. This case study documents the investigation, not a claimed successful incident resolution.

All private network identifiers, full command output and sensitive configuration details have been excluded.
