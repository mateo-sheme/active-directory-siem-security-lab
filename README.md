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

[Full infrastructure documentation](documentation/01-lab-setup.md)

### Phase 2 — Attack Simulation

The controlled assessment investigated email-based initial access, endpoint access, privilege escalation, local account creation, administrative group modification, domain discovery and potential lateral movement.

Endpoint access and local account modification were demonstrated. Some privilege escalation attempts failed, and successful compromise of the Domain Controller was not established. The security policy modification was attempted but its final effective state was not verified.

[Full attack simulation documentation](documentation/02-attack-simulation.md)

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

[Full SIEM analysis](documentation/03-siem-analysis.md)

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
