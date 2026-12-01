# 02 — Attack Simulation

[Repository home](../README.md) | [Previous: Lab setup](01-lab-setup.md) | [Next: SIEM analysis](03-siem-analysis.md)

## Scope and methodology

This educational assessment explored how suspicious email attachments, endpoint privileges and weak identity controls can affect a Windows environment. Kali Linux and Metasploit were used for security testing; Wazuh provided defensive visibility. The following describes the evidence in slides 9–16 without distributing payloads, credentials or a reproducible compromise procedure.

| Security testing | Defensive monitoring |
|---|---|
| ![Metasploit](../assets/logos/metasploit-logo.png) | ![Wazuh](../assets/logos/wazuh-logo.png) |
| Metasploit | Wazuh |

## 1. Email-based initial access scenario

The presentation documents a suspicious attachment delivered through email, followed by a downloaded executable on the Windows endpoint. The exercise illustrates how a misleading filename can obscure the actual file type and why email delivery controls and endpoint protection matter.

![Sanitized email-delivery evidence](../screenshots/02-attack-simulation/01-email-delivery-redacted.png)

![Downloaded attachment evidence](../screenshots/02-attack-simulation/02-email-attachment.png)

The original email screenshot contains external service details and authentication secrets. Public evidence must be permanently sanitized. The presentation does not establish that the email infrastructure itself was isolated or that its owner authorized the test.

## 2. Test artifact preparation

The project used Metasploit to prepare a test executable for demonstrating remote endpoint access. The public evidence should show the relevant outcome while removing executable-generation commands and sensitive configuration details.

![Sanitized test artifact preparation evidence](../screenshots/02-attack-simulation/03-payload-configuration.png)

## 3. Endpoint access

A session was established on the Windows endpoint, and the captured system information identifies Windows 11 and a local administrative account context. This demonstrates endpoint access; it does not establish control of the domain controller.

![Sanitized endpoint access evidence](../screenshots/02-attack-simulation/04-endpoint-access.png)

The system information in this capture reports `WORKGROUP`, whereas the lab setup capture reports `lab.local`. The exact sequence of domain membership changes is not documented, so these captures should not be treated as proof that the endpoint was domain-joined during every test.

## 4. Privileged account modification

One capture shows successful elevation to SYSTEM and successful creation of a local account followed by modification of local administrative group membership. This demonstrates the impact of privileged endpoint access and motivates monitoring for account and group changes. The evidence does not establish domain administrator privileges.

![Sanitized local account modification evidence](../screenshots/02-attack-simulation/05-local-account-creation.png)

## 5. Domain discovery

A later capture shows discovery of the domain name, NetBIOS name and domain controller identity. An additional domain-user discovery operation appears in the screenshot, but its results are not visible. Domain discovery is therefore evidenced; successful enumeration of domain users is not confirmed.

![Sanitized domain discovery evidence](../screenshots/02-attack-simulation/06-domain-enumeration.png)

## 6. Security policy modification attempt

The project attempted to modify a Windows security setting related to User Account Control (UAC). The screenshot includes command errors, and no post-change verification is shown. The result should be recorded as attempted, not as confirmed disabling of UAC or antivirus protection.

![Sanitized security policy modification attempt](../screenshots/02-attack-simulation/07-security-policy-attempt.png)

## 7. Failed elevation and account modification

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
