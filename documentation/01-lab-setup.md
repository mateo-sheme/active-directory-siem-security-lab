# 01 — Lab Setup

[Repository home](../README.md) | [Next: Attack simulation](02-attack-simulation.md)

## Overview

I built a four-machine virtual lab to explore Windows identity infrastructure, endpoint security testing and centralized monitoring. The following configuration was documented in the project presentation (slides 3–7).

| Machine | Private lab IP | Role |
|---|---|---|
| Kali Linux | 192.168.88.210 | Security testing workstation |
| Windows Server | 192.168.88.211 | Active Directory domain controller |
| VictimPC | 192.168.88.212 | Windows 11 endpoint |
| MonitoringVM | 192.168.88.209 | Wazuh monitoring infrastructure |

```mermaid
flowchart LR
    K[Kali Linux] -->|Security assessment| V[Windows 11 endpoint]
    V -->|Domain communication| D[Windows Server AD DS]
    V -->|Agent telemetry| W[Wazuh Manager]
    D -->|Agent telemetry| W
    subgraph MonitoringVM[Monitoring VM — Docker]
      W --> I[Wazuh Indexer]
      I --> B[Wazuh Dashboard]
    end
```

This is a logical topology, not a verified firewall or network isolation diagram.

## 1. Kali Linux workstation

I prepared Kali Linux as the security testing machine. The screenshot shows the SSH service starting and its status reported as active. This confirms that SSH was running at the time of capture, not that remote access was restricted or hardened.

![Kali Linux SSH service](../screenshots/01-lab-setup/01-kali-linux-setup.png)

## 2. Active Directory deployment

I installed Active Directory Domain Services (AD DS) and associated administration tools on Windows Server through Server Manager. The screenshot shows installation in progress, including Group Policy Management and AD administration tools.

![AD DS installation](../screenshots/01-lab-setup/02-active-directory-installation.png)

The domain used in the lab was `lab.local`. The subsequent endpoint verification provides evidence of domain connectivity.

## 3. Windows endpoint configuration

I configured the Windows 11 workstation to communicate with the domain controller. A PowerShell domain membership query returned `lab.local`, and a ping to the domain resolved to the domain controller's private IP address and returned four successful replies.

![Domain membership and connectivity](../screenshots/01-lab-setup/03-domain-joined-victim.png)

This validates domain membership at the time of this capture and basic IP connectivity. It does not independently validate Kerberos, Group Policy application or every AD service.

## 4. Wazuh deployment with Docker

I deployed the Wazuh 4.14.5 single-node stack using Docker. The container listing shows three running components:

- **Manager:** receives and analyzes endpoint telemetry.
- **Indexer:** stores searchable security data.
- **Dashboard:** provides the investigation interface.

![Wazuh Docker containers](../screenshots/01-lab-setup/04-wazuh-docker-containers.png)

The screenshot verifies running containers, but not production readiness, TLS hardening, retention policies or high availability.

## 5. Endpoint monitoring agents

I installed Wazuh agents on WindowsServer and VictimPC. The dashboard shows two active agents and no disconnected or pending agents at the time of capture.

![Wazuh agent deployment](../screenshots/01-lab-setup/05-wazuh-agent-deployment.png)

## Outcome

The lab provided a functional Windows domain environment and centralized visibility into two monitored Windows machines. The presentation does not specify the hypervisor, exact Windows Server release, VM resource allocations or complete network configuration; these are not assumed here.
