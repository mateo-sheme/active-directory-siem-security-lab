# Active Directory & SIEM Cybersecurity Lab

![Active Directory](https://img.shields.io/badge/Active_Directory-Windows_Server-blue)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-005571)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-Security_Testing-557C94)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED)
![Metasploit](https://img.shields.io/badge/Metasploit-Security_Testing-red)

## Project Overview

This project demonstrates the design, deployment and security assessment of a virtualized enterprise-style Windows Active Directory environment. I built a four-machine lab integrating identity management, offensive security testing and centralized security monitoring.

The objective was to investigate endpoint compromise, evaluate security controls and analyze security telemetry using Wazuh SIEM/XDR.

## Project Objectives

- Deploy Active Directory Domain Services and a Windows 11 domain-joined endpoint.
- Deploy a containerized Wazuh SIEM and enroll Windows monitoring agents.
- Conduct controlled endpoint security testing and investigate privilege and account changes.
- Assess domain discovery and potential lateral movement.
- Analyze vulnerability inventory, security alerts and authentication failures.
- Document security weaknesses and propose defensive improvements.

## Lab Architecture

![Lab Architecture](architecture/lab-topology.png)

| Machine | Technology | Purpose |
|---|---|---|
| Domain Controller | Windows Server / AD DS | Identity and domain management |
| VictimPC | Windows 11 | Monitored test endpoint |
| Attacker VM | Kali Linux / Metasploit | Controlled security assessment |
| Monitoring VM | Docker / Wazuh 4.14.5 | Centralized security monitoring |

**Active Directory domain:** `lab.local`

## Technologies Used

| Category | Technologies |
|---|---|
| Identity management | Active Directory Domain Services |
| Operating systems | Windows Server, Windows 11, Kali Linux |
| Security testing | Metasploit Framework |
| SIEM/XDR | Wazuh Manager, Indexer, Dashboard and Agents |
| Containerization | Docker |
| Administration and telemetry | PowerShell, Windows Event Logs |

## Project Walkthrough

### Phase 1 — Infrastructure Deployment

I configured Active Directory, verified Windows endpoint domain membership, deployed Wazuh in Docker and enrolled both Windows machines as monitoring agents.

![Wazuh agent deployment](screenshots/01-lab-setup/05-wazuh-agent-deployment.png)

*Wazuh dashboard showing two active Windows agents.*

## 1.1 Lab Setup

[Repository home](../README.md) | [Next: Attack simulation](02-attack-simulation.md)

## 1.2 Overview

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

## 1.3 Kali Linux workstation

I prepared Kali Linux as the security testing machine. The screenshot shows the SSH service starting and its status reported as active. This confirms that SSH was running at the time of capture, not that remote access was restricted or hardened.

![Kali Linux SSH service](../screenshots/01-lab-setup/01-kali-linux-setup.png)

## 1.4 Active Directory deployment

I installed Active Directory Domain Services (AD DS) and associated administration tools on Windows Server through Server Manager. The screenshot shows installation in progress, including Group Policy Management and AD administration tools.

![AD DS installation](../screenshots/01-lab-setup/02-active-directory-installation.png)

The domain used in the lab was `lab.local`. The subsequent endpoint verification provides evidence of domain connectivity.

## 1.5 Windows endpoint configuration

I configured the Windows 11 workstation to communicate with the domain controller. A PowerShell domain membership query returned `lab.local`, and a ping to the domain resolved to the domain controller's private IP address and returned four successful replies.

![Domain membership and connectivity](../screenshots/01-lab-setup/03-domain-joined-victim.png)

This validates domain membership at the time of this capture and basic IP connectivity. It does not independently validate Kerberos, Group Policy application or every AD service.

## 1.6 Wazuh deployment with Docker

I deployed the Wazuh 4.14.5 single-node stack using Docker. The container listing shows three running components:

- **Manager:** receives and analyzes endpoint telemetry.
- **Indexer:** stores searchable security data.
- **Dashboard:** provides the investigation interface.

![Wazuh Docker containers](../screenshots/01-lab-setup/04-wazuh-docker-containers.png)

The screenshot verifies running containers, but not production readiness, TLS hardening, retention policies or high availability.

## 1.7 Endpoint monitoring agents

I installed Wazuh agents on WindowsServer and VictimPC. The dashboard shows two active agents and no disconnected or pending agents at the time of capture.

![Wazuh agent deployment](../screenshots/01-lab-setup/05-wazuh-agent-deployment.png)

## Outcome

The lab provided a functional Windows domain environment and centralized visibility into two monitored Windows machines. The presentation does not specify the hypervisor, exact Windows Server release, VM resource allocations or complete network configuration; these are not assumed here.

### Phase 2 — Attack Simulation

The controlled assessment investigated email-based initial access, endpoint access, privilege escalation, local account creation, administrative group modification, domain discovery and potential lateral movement.

Endpoint access and local account modification were demonstrated. Some privilege escalation attempts failed, and successful compromise of the Domain Controller was not established. The security policy modification was attempted but its final effective state was not verified.

## 2.1 Attack Simulation

[Repository home](../README.md) | [Previous: Lab setup](01-lab-setup.md) | [Next: SIEM analysis](03-siem-analysis.md)

## 2.2 Scope and methodology

This educational assessment explored how suspicious email attachments, endpoint privileges and weak identity controls can affect a Windows environment. Kali Linux and Metasploit were used for security testing; Wazuh provided defensive visibility. The following describes the evidence in slides 9–16 without distributing payloads, credentials or a reproducible compromise procedure.

| Security testing | Defensive monitoring |
|---|---|
| ![Metasploit](../assets/logos/metasploit-logo.png) | ![Wazuh](../assets/logos/wazuh-logo.png) |
| Metasploit | Wazuh |

## 2.3 Email-based initial access scenario

The presentation documents a suspicious attachment delivered through email, followed by a downloaded executable on the Windows endpoint. The exercise illustrates how a misleading filename can obscure the actual file type and why email delivery controls and endpoint protection matter.

![Sanitized email-delivery evidence](../screenshots/02-attack-simulation/01-email-delivery-redacted.png)

![Downloaded attachment evidence](../screenshots/02-attack-simulation/02-email-attachment.png)

The original email screenshot contains external service details and authentication secrets. Public evidence must be permanently sanitized. The presentation does not establish that the email infrastructure itself was isolated or that its owner authorized the test.

## 2.4 Test artifact preparation

The project used Metasploit to prepare a test executable for demonstrating remote endpoint access. The public evidence should show the relevant outcome while removing executable-generation commands and sensitive configuration details.

![Sanitized test artifact preparation evidence](../screenshots/02-attack-simulation/03-payload-configuration.png)

## 2.5 Endpoint access

A session was established on the Windows endpoint, and the captured system information identifies Windows 11 and a local administrative account context. This demonstrates endpoint access; it does not establish control of the domain controller.

![Sanitized endpoint access evidence](../screenshots/02-attack-simulation/04-endpoint-access.png)

The system information in this capture reports `WORKGROUP`, whereas the lab setup capture reports `lab.local`. The exact sequence of domain membership changes is not documented, so these captures should not be treated as proof that the endpoint was domain-joined during every test.

## 2.6 Privileged account modification

One capture shows successful elevation to SYSTEM and successful creation of a local account followed by modification of local administrative group membership. This demonstrates the impact of privileged endpoint access and motivates monitoring for account and group changes. The evidence does not establish domain administrator privileges.

![Sanitized local account modification evidence](../screenshots/02-attack-simulation/05-local-account-creation.png)

## 2.7 Domain discovery

A later capture shows discovery of the domain name, NetBIOS name and domain controller identity. An additional domain-user discovery operation appears in the screenshot, but its results are not visible. Domain discovery is therefore evidenced; successful enumeration of domain users is not confirmed.

![Sanitized domain discovery evidence](../screenshots/02-attack-simulation/06-domain-enumeration.png)

## 2.8 Security policy modification attempt

The project attempted to modify a Windows security setting related to User Account Control (UAC). The screenshot includes command errors, and no post-change verification is shown. The result should be recorded as attempted, not as confirmed disabling of UAC or antivirus protection.

![Sanitized security policy modification attempt](../screenshots/02-attack-simulation/07-security-policy-attempt.png)

## 2.9 Failed elevation and account modification

A subsequent capture shows a failed privilege escalation attempt and access-denied errors during account creation. This contrasts with the earlier successful privileged operation and illustrates that results depend on the security context of the session.

![Sanitized failed privilege escalation evidence](../screenshots/02-attack-simulation/08-privilege-escalation-failure.png)

Although the original slide refers to Windows Server login attempts, this particular screenshot does not independently demonstrate lateral movement. Server-side authentication observations are discussed in [SIEM analysis](03-siem-analysis.md).

## Assessment results

| Activity | Evidence status |
|---|---|
| Suspicious attachment delivery/download | Observed |
| Remote endpoint session | Observed |
| SYSTEM elevation and local account modification | Observed in one capture |
| Domain discovery | Observed |
| Domain user enumeration results | Not shown |
| Security policy change | Attempted; unverified |
| Subsequent privilege escalation | Failed |
| Domain controller compromise | Not demonstrated |

## Defensive implications

Prioritize attachment filtering, least privilege, monitoring of privileged group changes, endpoint protection and authentication telemetry. No executable payloads or credential material belong in the public repository. All future testing should be limited to explicitly authorized systems and isolated test services.

### Phase 3 — SIEM Monitoring and Analysis

I reviewed the endpoint vulnerability inventory and security dashboards for both monitored Windows systems.

![VictimPC alerts](screenshots/03-siem-monitoring/02-victim-pc-alerts.png)

| VictimPC dashboard metric | Observed value |
|---|---:|
| Total alerts | 1,408 |
| Alerts at level 12 or above | 1 |
| Authentication failures | 0 |

![Windows Server alerts](screenshots/03-siem-monitoring/03-windows-server-alerts.png)

The authentication-failure-filtered Windows Server view displayed four authentication failures. These dashboard observations do not establish that every alert was caused by the simulated attack or that successful logons did not occur outside the filtered view.

## 3.1 SIEM Analysis

[Repository home](../README.md) | [Previous: Attack simulation](02-attack-simulation.md) | [Next: Security recommendations](04-security-recommendations.md)

## 3.2 Overview

I used the Wazuh dashboard to inspect vulnerability inventory and security alerts from VictimPC and WindowsServer. The evidence comes from slides 18–20 of the presentation. Dashboard observations are distinguished from confirmed detections of specific attack actions.

## 3.3 Endpoint vulnerability inventory

The vulnerability detection inventory lists Windows 11 package findings, including medium- and high-severity vulnerabilities. This demonstrates visibility into endpoint vulnerability exposure and provides a starting point for patch prioritization.

![VictimPC vulnerability inventory](../screenshots/03-siem-monitoring/01-vulnerability-inventory.png)

The original slide describes TCP connection logs, but the displayed interface is the vulnerability inventory. It does not establish detection of a particular TCP session or exploitation of any listed vulnerability.

## 3.4 Windows endpoint alerts

The threat hunting dashboard for VictimPC (agent 002) shows the following values in the captured view:

| Metric | Observed value |
|---|---:|
| Total | 1,408 |
| Level 12 or above | 1 |
| Authentication failures | 0 |

![VictimPC threat hunting dashboard](../screenshots/03-siem-monitoring/02-victim-pc-alerts.png)

Visible alert groups include Windows security, system, application, policy changes, account changes and authentication-related activity. These categories provide investigation leads, not proof that a particular event was caused by the simulation. The screenshot does not identify the high-severity alert's rule ID or raw event.

## 3.5 Windows Server authentication monitoring

The WindowsServer (agent 003) threat hunting view uses an authentication-failure filter and a last-24-hours time range.

| Metric | Observed value |
|---|---:|
| Total | 4 |
| Level 12 or above | 0 |
| Authentication failures | 4 |
| Authentication successes | 0 |

![Windows Server authentication failures](../screenshots/03-siem-monitoring/03-windows-server-alerts.png)

This confirms four authentication-failure alerts in the displayed filtered view. The zero success count does not establish that no successful logons occurred on the server outside that filter. Raw event records are required to attribute the failures to the simulated endpoint activity.

## 3.6 Proposed investigation workflow

The following is a recommended extension, not an investigation already completed in the presentation:

1. Establish a baseline and a precise test time window, normalizing time zones.
2. Filter Wazuh by endpoint, event time and relevant rule groups.
3. Inspect raw Windows event details and source information.
4. Correlate account, process and authentication events with recorded test outcomes.
5. Record rule IDs, severity, event timestamps and supporting evidence.
6. Classify results as detected, not detected, or insufficient evidence.

### Windows event IDs to investigate

| Event ID | Meaning | Investigation relevance |
|---|---|---|
| 4624 | Successful logon | Validate authentication context |
| 4625 | Failed logon | Investigate server authentication failures |
| 4688 | New process created | Investigate suspicious execution if auditing is enabled |
| 4720 | User account created | Investigate unexpected local or domain accounts |
| 4732 | Member added to security-enabled local group | Investigate privilege changes |
| 4672 | Special privileges assigned to new logon | Review privileged logon context |
| 1102 | Audit log cleared | Investigate potential loss of security telemetry |

These are suggested event sources. The presentation does not confirm that all were collected or triggered Wazuh rules.

## Conclusion

The project demonstrates centralized endpoint and server monitoring, vulnerability visibility and authentication-failure observations. It does not establish a complete attack detection timeline, detection coverage percentage, automatic blocking or response time. Those require raw logs and repeatable validation.

### Phase 4 — Security Findings and Recommendations

| Security concern | Recommended mitigation |
|---|---|
| Weak passwords | Strong, unique passwords and appropriate authentication policies |
| Excessive endpoint privileges | Least privilege and restricted administrative access |
| Suspicious email attachments | Email filtering and endpoint protection |
| Unauthorized account changes | Monitor local account and group modifications |
| Potential lateral movement | Network segmentation and restricted access |
| Delayed security response | Automated SIEM notifications |
| Endpoint vulnerabilities | Regular patching and vulnerability management |
| Limited event correlation | Correlate event-level evidence with test timelines |

[Full security recommendations](documentation/04-security-recommendations.md)

## Project Results and Limitations

| Assessment area | Outcome |
|---|---|
| Active Directory deployment | Documented |
| Windows domain membership | Verified in setup screenshot |
| Wazuh agent enrollment | Two active agents |
| Endpoint access | Demonstrated |
| Local account and group modification | Demonstrated in one test |
| Privilege escalation | Mixed results across tests |
| Domain discovery | Domain information retrieved |
| Domain Controller compromise | Not established |
| SIEM monitoring | Dashboard observations documented |
| Attack-to-alert correlation | Requires event-level validation |

One endpoint session screenshot reports `WORKGROUP`, while the setup screenshot confirms `lab.local` membership. The available evidence does not establish the timing of domain membership changes.

## Project Documentation

| Document | Contents |
|---|---|
| [01 — Lab Setup](documentation/01-lab-setup.md) | Infrastructure, domain setup and Wazuh deployment |
| [02 — Attack Simulation](documentation/02-attack-simulation.md) | Security assessment scenarios and observed outcomes |
| [03 — SIEM Analysis](documentation/03-siem-analysis.md) | Vulnerability inventory, alerts and authentication monitoring |
| [04 — Security Recommendations](documentation/04-security-recommendations.md) | Defensive controls and mitigation strategies |
| [05 — Lessons Learned](documentation/05-lessons-learned.md) | Skills, limitations and future development |

## Repository Structure

```text
active-directory-siem-security-lab/
├── README.md
├── .gitignore
├── architecture/
│   └── lab-topology.png
├── assets/
│   └── logos/
│       ├── wazuh-logo.png
│       └── metasploit-logo.png
├── documentation/
│   ├── 01-lab-setup.md
│   ├── 02-attack-simulation.md
│   ├── 03-siem-analysis.md
│   ├── 04-security-recommendations.md
│   └── 05-lessons-learned.md
├── screenshots/
│   ├── 01-lab-setup/
│   │   └── [5 technical screenshots]
│   ├── 02-attack-simulation/
│   │   └── [8 technical screenshots]
│   └── 03-siem-monitoring/
│       └── [3 technical screenshots]
└── presentation/
    └── cybersecurity-project-sanitized.pdf
```

The tree represents the intended complete repository layout. The Mermaid diagram above does not require the optional architecture PNG.

## Key Learning Outcomes

- Active Directory administration and domain integration.
- Virtualized enterprise-style network architecture.
- Docker-based security infrastructure deployment.
- Windows endpoint security and privilege management.
- Penetration testing fundamentals.
- SIEM administration, vulnerability analysis and security event investigation.
- Evidence-based security reporting and mitigation planning.

## Future Improvements

- [ ] Integrate Sysmon for enhanced endpoint telemetry.
- [ ] Develop custom Wazuh detection rules.
- [ ] Correlate security events with the assessment timeline.
- [ ] Map validated observations to MITRE ATT&CK techniques.
- [ ] Configure automated security notifications.
- [ ] Strengthen Active Directory security policies and network segmentation.
- [ ] Develop an incident response playbook.
- [ ] Automate infrastructure deployment.

## Ethical Disclaimer

This project documents educational cybersecurity testing against designated lab systems. Its purpose is to demonstrate security assessment, monitoring and defensive analysis. Testing must be limited to systems for which explicit authorization has been obtained.

Only sanitized screenshots and documentation should be published. Executable payloads, credentials, authentication transcripts and sensitive external infrastructure information must be excluded.

## Author

**Mateo Sheme** — Cybersecurity lab project.
